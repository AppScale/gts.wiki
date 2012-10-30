Make a separate branch named after the release. Merge in org/testing.

Update the version number on each of these files:

* VERSION
* README
* debian/appscale_install_functions.sh

Do the same for the tools, changing these files:

* README
* lib/common_functions.rb (change `VER_NUM`).

Make an EC2 image with AppScale on it. To do that, first start up a clean Ubuntu Lucid VM by running `ec2-run-instances -n 1 -k yourkeyname ami-c7b202ae`. Make sure your default security group has port 22 open for ssh, and then log into it when it boots up as the `ubuntu` user. Then build AppScale in the usual fashion, from your new branches (here, shatterednirvana has pushed branches named `1.6.3`):

```
apt-get install -y git-core  # installs git
git clone git://github.com/shatterednirvana/appscale.git
cd appscale
git fetch origin 1.6.3
git checkout -b 1.6.3 origin/1.6.3
cd debian
bash appscale_build.sh
```

more to come as I do the release