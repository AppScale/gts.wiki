Perform Acceptance Testing
-------------
Perform the Acceptance Testing Procedure (ATP) on each of the following infrastructures:

* EC2
* GCE
* Eucalyptus
* VirtualBox
* KVM

Update Version Numbers in the Code
-------------
Make a separate branch named after the release. Merge in org/testing.
Update the version number on each of these files:

* VERSION
* README
* RELEASE
* debian/appscale_install_functions.sh
* AppController/lib/helperfunctions.rb (change `VER_NUM`)
* lib/constants.py

Do the same for the tools, changing these files:

* README
* lib/local_state.py (change `APPSCALE_VERSION`)

EC2 Image
-------------
Make an EC2 image with AppScale on it. To do that, first start up a clean Ubuntu Lucid VM by running `ec2-run-instances -n 1 -k yourkeyname ami-c7b202ae`. Make sure your default security group has port 22 open for ssh, and then log into it when it boots up as the `ubuntu` user. Then build AppScale in the usual fashion, from your new branches (here, shatterednirvana has pushed branches named `1.6.3`):

NOTE: There is now a script available for this build process found in appscale/build_script.sh

```
apt-get install -y git-core  # installs git
git clone git://github.com/AppScale/appscale.git
cd appscale
git fetch origin 1.6.3
git checkout -b 1.6.3 origin/1.6.3
cd debian
bash appscale_build.sh # this takes about 45 minutes as of 1.6.3
```

And then build the tools as usual:

```
cd
git clone git://github.com/AppScale/appscale-tools.git
cd appscale-tools
git fetch origin 1.6.3
git checkout -b 1.6.3 origin/1.6.3
cd debian
bash appscale_build.sh # should be less than a minute as of 1.6.3
```

Log out of your image, make it into an EBS-backed image, and make it public:

```
ec2-create-image -n "appscale-1.6.3" <instance_id> # returns an AMI
ec2-modify-image-attribute <ami_id> --launch-permission -a all
```

And then you're good to go! Wait for the image to become available before you try to use it though. You can check with `ec2-describe-instances`:

Image not ready:
```
outer-haven:~ cgb$ ec2-describe-images -o self | grep ami-52912a3b
IMAGE   ami-52912a3b    userid/appscale1.6.3      userid    pending private         x86_64  machine aki-6a0cf803                    ebs     paravirtual     xen
```

Image is ready:
```
outer-haven:~ cgb$ ec2-describe-images -o self | grep ami-52912a3b
IMAGE   ami-52912a3b    userid/appscale1.6.3      userid    available       private         x86_64  machine aki-6a0cf803                    ebs     paravirtual     xen
```

GCE Image
-------------
Start up a blank lucid image:

```
gcutil addinstance baz # choose lucid64 as the image type, and choose an instance type with a scratch disk
gcutil ssh
sudo su
```

Tell your instance that it's a Lucid instance, by opening `/etc/lsb-release` and replacing its contents with:

```
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=10.04
DISTRIB_CODENAME=lucid
DISTRIB_DESCRIPTION="Ubuntu 10.04.4 LTS"
```

Next, replace the contents of `/etc/apt/sources.list` with:

```
#
# deb cdrom:[Ubuntu-Server 10.04.4 LTS _Lucid Lynx_ - Release amd64 (20120214.2)]/ lucid main restricted

# deb cdrom:[Ubuntu-Server 10.04.4 LTS _Lucid Lynx_ - Release amd64 (20120214.2)]/ lucid main restricted
# See http://help.ubuntu.com/community/UpgradeNotes for how to upgrade to
# newer versions of the distribution.

deb http://us.archive.ubuntu.com/ubuntu/ lucid main restricted
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid main restricted

## Major bug fix updates produced after the final release of the
## distribution.
deb http://us.archive.ubuntu.com/ubuntu/ lucid-updates main restricted
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid-updates main restricted

## N.B. software from this repository is ENTIRELY UNSUPPORTED by the Ubuntu
## team. Also, please note that software in universe WILL NOT receive any
## review or updates from the Ubuntu security team.
deb http://us.archive.ubuntu.com/ubuntu/ lucid universe
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid universe
deb http://us.archive.ubuntu.com/ubuntu/ lucid-updates universe
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid-updates universe

## N.B. software from this repository is ENTIRELY UNSUPPORTED by the Ubuntu
## team, and may not be under a free licence. Please satisfy yourself as to
## your rights to use the software. Also, please note that software in
## multiverse WILL NOT receive any review or updates from the Ubuntu
## security team.
deb http://us.archive.ubuntu.com/ubuntu/ lucid multiverse
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid multiverse
deb http://us.archive.ubuntu.com/ubuntu/ lucid-updates multiverse
deb-src http://us.archive.ubuntu.com/ubuntu/ lucid-updates multiverse

## Uncomment the following two lines to add software from the 'backports'
## repository.
## N.B. software from this repository may not have been tested as
## extensively as that contained in the main release, although it includes
## newer versions of some applications which may provide useful features.
## Also, please note that software in backports WILL NOT receive any review
## or updates from the Ubuntu security team.
# deb http://us.archive.ubuntu.com/ubuntu/ lucid-backports main restricted universe multiverse
# deb-src http://us.archive.ubuntu.com/ubuntu/ lucid-backports main restricted universe multiverse

## Uncomment the following two lines to add software from Canonical's
## 'partner' repository.
## This software is not part of Ubuntu, but is offered by Canonical and the
## respective vendors as a service to Ubuntu users.
# deb http://archive.canonical.com/ubuntu lucid partner
# deb-src http://archive.canonical.com/ubuntu lucid partner

deb http://security.ubuntu.com/ubuntu lucid-security main restricted
deb-src http://security.ubuntu.com/ubuntu lucid-security main restricted
deb http://security.ubuntu.com/ubuntu lucid-security universe
deb-src http://security.ubuntu.com/ubuntu lucid-security universe
deb http://security.ubuntu.com/ubuntu lucid-security multiverse
deb-src http://security.ubuntu.com/ubuntu lucid-security multiverse
deb http://ppa.launchpad.net/fkrull/deadsnakes/ubuntu lucid main
deb-src http://ppa.launchpad.net/fkrull/deadsnakes/ubuntu lucid main
deb http://archive.canonical.com/ lucid partner
deb http://www.rabbitmq.com/debian/ testing main
```

Enable root login over ssh, in `/etc/ssh/sshd_config` (set `PermitRootLogin yes`). Next, run `chmod +r /etc/hosts`. Then install AppScale on the image:

```
cd /root
wget -O - http://bootstrap.appscale.com | sh
```

Next, mount the scratch disk and bundle the image on it:

```
sudo mkdir /mnt/scratch
sudo /usr/share/google/safe_format_and_mount -m "mkfs.ext4 -F" /dev/disk/by-id/google-ephemeral-disk-0 /mnt/scratch
python /usr/share/imagebundle/image_bundle.py -r / -o /mnt/scratch --log_file=/tmp/abc.log
```

Upload it to Google Cloud Storage:
```
gsutil config
gsutil mb gs://appscale-1-8-0
cd /mnt/scratch
mv uuid.image.tar.gz release.image.tar.gz  # replace uuid with the actual uuid
gsutil cp /mnt/scratch/release.image.tar.gz gs://appscale-1-8-0/
```

Log out and register your image:
```
gcutil addimage appscale-1-8-0 gs://appscale-1-8-0/release.image.tar.gz
```

Upload Images to S3
-------------
Upload the images for each infrastructure to S3 under the bucket 'appscale' and the path 'releases/VERSION', where VERSION is the new version of AppScale.
* EC2
* GCE
* Eucalyptus
* VirtualBox
* KVM

Merge Testing into Master
-------------
Send a pull request for appscale and appscale-tools to merge in the testing branch with the master branch. Once it's accepted, do a `git fetch org && git tag 1.X.Y && git push org --tags` on both appscale and appscale-tools.

Update the Version Number of the Downloads Page
-------------
Update the appscale-bootstrap app with the new version number once the release has gone live.
* git clone git://github.com/AppScale/appscale-bootstrap.git
* edit: bootstrap.py
* Search for the old release number, replace it with the new one. Save.
* run "appcfg.py update ." to publish to GAE.
* Send out a pull request with the change

Update the appscale-filehosting app (the Downloads page) in `templates/index.html` (search for `{% if app_metadatum["version"]  != "1.7.0" %}`), bump the version number there, and update the app on App Engine.

Add links to http://downloads.appscale.com for each of the release artifacts.

Also, update the "Fast Start" page on http://www.appscale.com/whyappscale with the new AMI.

Update the Version Numbers of the Github wiki pages
-------------
Go through the documentation on the Github wiki pages and update the version number.  Also, proof read all the docs for changes that have been made this sprint.

Publicize the release
-------------
* Write a blog post on the release.
* Send out a release email to the appscale community list.
* Post on social media outlets:
  * Google+
     * +1'd by everyone, shared by everyone.
  * Twitter
     * Re-tweeted by everyone.
  * Facebook
     * Liked by everyone, shared by everyone.
* Submit to technology websites.
  * reddit.com
    * Python, Technology, Java, Go, AppEngine, Programming, OpenSource, WebDev, CloudComputing, Cassandra, etc.
  * Hacker News
  * slashdot
  * freecode
  * sourceforge
  * vagrant boxes
  * Pinapple.io
* Update version number on Wikipedia page