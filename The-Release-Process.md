Make a separate branch named after the release. Merge in org/testing.

Update the version number on each of these files:

* VERSION
* README
* debian/appscale_install_functions.sh
* AppController/lib/helperfunctions.rb (change `VER_NUM`)

Do the same for the tools, changing these files:

* README
* lib/common_functions.rb (change `VER_NUM`)

Make an EC2 image with AppScale on it. To do that, first start up a clean Ubuntu Lucid VM by running `ec2-run-instances -n 1 -k yourkeyname ami-c7b202ae`. Make sure your default security group has port 22 open for ssh, and then log into it when it boots up as the `ubuntu` user. Then build AppScale in the usual fashion, from your new branches (here, shatterednirvana has pushed branches named `1.6.3`):

```
apt-get install -y git-core  # installs git
git clone git://github.com/shatterednirvana/appscale.git
cd appscale
git fetch origin 1.6.3
git checkout -b 1.6.3 origin/1.6.3
cd debian
bash appscale_build.sh # this takes about 45 minutes as of 1.6.3
```

And then build the tools as usual:

```
cd
git clone git://github.com/shatterednirvana/appscale-tools.git
cd appscale-tools
git fetch origin 1.6.3
git checkout -b 1.6.3 origin/1.6.3
cd debian
bash appscale_build.sh # should be less than a minute as of 1.6.3
```

Log out of your image, make it into an EBS-backed image, and make it public:

```
ec2-create-image -n "AppScale, Version 1.6.3" <instance_id> # returns an AMI
ec2-modify-image-attribute <ami_id> --launch-permission -a all
```

And then you're good to go!
