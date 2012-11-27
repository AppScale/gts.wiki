# Deploying AppScale on VirtualBox

AppScale can deploy on VirtualBox to provide you with a quick, simple way to run AppScale on your laptop or server. We begin by detailing the software you need to install first, and then continue by explaining how to run AppScale itself.

## Step 1: Install VirtualBox

## Step 2: Install Vagrant

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following:

```
gem install vagrant
```

## Step 3: Download the AppScale tools

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following:

```
git clone git://github.com/AppScale/appscale-tools.git
cd appscale-tools
git checkout 1.6.4
```

## Step 4: Download an AppScale virtual machine

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following to place an AppScale virtual machine at `~/appscale1.6.4`:

```
mkdir -p ~/appscale1.6.4
cd ~/appscale.1.6.4
vagrant box add appscale1.6.4 http://appscale.cs.ucsb.edu/appscale_files/appscale1.6.4.box
vagrant init
```

## Step 5: Configure and start your virtual machine

The `vagrant init` command from the last step creates a `Vagrantfile` in the current directory (`~/appscale1.6.4` in this example). Next, we need to modify this file to give our VM an IP address that our host machine can access it on. Therefore, open `Vagrantfile` and change this line:

```
 # config.vm.network :hostonly, "192.168.33.10"
```

to this:

```
  config.vm.network :hostonly, "192.168.33.10"
```

which will give your VM the IP address `192.168.33.10`. Next, start your AppScale virtual machine:

```
vagrant up
```