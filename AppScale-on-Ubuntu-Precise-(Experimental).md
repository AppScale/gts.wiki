In a clean Ubuntu Precise virtual machine, begin by running the following:

```
sudo su
# First, install git
apt-get install -y git-core

# Next, grab the main and tools branches from git
cd /root
git clone git://github.com/AppScale/appscale --branch precise
git clone git://github.com/AppScale/appscale-tools --branch precise

# Install main
cd /root
cd appscale/debian
bash appscale_build.sh

# Install the tools
cd /root
cd appscale-tools/debian
bash appscale_build.sh

```

You now have an AppScale image ready to go.