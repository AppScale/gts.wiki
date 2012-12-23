# Deploying AppScale on VirtualBox

AppScale can deploy on VirtualBox to provide you with a quick, simple way to run AppScale on your laptop or server. We begin by detailing the software you need to install first, and then continue by explaining how to run AppScale itself.

## Step 1: Install VirtualBox

Download and install VirtualBox from their web page. Here's a [[link to their download page.|http://www.virtualbox.org/wiki/Downloads]]

## Step 2: Install Vagrant

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following:

```
sudo gem install vagrant
```
If you get an error of the form <i>ERROR:  Error installing vagrant</i>, verify that your version of the gems is correct (and fix if necessary via the following):

```
$ gem -v
1.3.5
vagrant requires rubygems version >= 1.3.6

to fix:
$ sudo gem install rubygems-update
$ cd /var/lib/gems/1.8/bin/
$ sudo ./update_rubygems 
$ gem -v
1.8.24
```
### Downloading the base box
Vagrant uses a base box to create VMs. Run the command below to download an Ubuntu 10.04 Lucid 64-bit box:

```
vagrant box add base http://files.vagrantup.com/lucid64.box
```

Verify that you have the correct box setup via:

```
to check:
$ vagrant box list
appscale1.6.4
base
```

## Step 3: Download the AppScale tools

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following:

```
git clone git://github.com/AppScale/appscale-tools.git
cd appscale-tools
```

## Step 4: Download an AppScale virtual machine

In a terminal window (`Applications -> Utilities -> Terminal` on a Mac), run the following to place an AppScale virtual machine at `~/appscale`:

```
mkdir -p ~/appscale
cd ~/appscale
vagrant box add appscale1.6.4 http://appscale.cs.ucsb.edu/appscale_files/appscale1.6.4.box
vagrant init
```

## Step 5: Configure and start your virtual machine

The `vagrant init` command from the last step creates a `Vagrantfile` in the current directory (`~/appscale` in this example). Next, we need to modify this file to give our VM an IP address that our host machine can access it on. Therefore, open `Vagrantfile` and change this line:

```
 # config.vm.network :hostonly, "192.168.33.10"
```

to this:

```
  config.vm.network :hostonly, "192.168.33.10"
```

which will give your VM the IP address `192.168.33.10`. Next, start your AppScale virtual machine, log into it, and change the root password:

```
vagrant up
vagrant ssh  # now you're in the VM as the 'vagrant' user
sudo su  # now you're in the VM as 'root'
passwd  # change your password and remember what you change it to
```

## Step 6: Tell the AppScale tools where your VM is

Begin by writing a configuration file that has your VM's IP address in it, which we call `ips.yaml`. For this example, you could do the following:

```
cd ~/appscale-tools/bin
cat >ips.yaml
---
:controller: 192.168.33.10
<hit control-C here>
```

Next, you need to set up SSH keys and that kind of stuff between your host machine and your VM. To do that, just run:

```
./appscale-add-keypair --ips ips.yaml
```

SSH here will ask you for the root password on your VM, which you set up earlier, so once you give it that, your keys will be all sync'ed up!

## Step 7: Run AppScale!

Finally, start AppScale up:

```
cd ~/appscale-tools/bin
./appscale-run-instances --ips ips.yaml -v
```

And you should see output resembling the following:

```
About to start AppScale over a non-cloud environment.
New secret key is ****************************C0nY
Log in to your head node: ssh -i /Users/cgb/.appscale/appscale.key root@192.168.33.10
{"table"=>"cassandra", "replication"=>"1", "keypath"=>"appscale.key", "keyname"=>"appscale", "hostname"=>"192.168.33.10", "autoscale"=>"true", "ips"=>"", "group"=>"appscale", "appengine"=>"1"}
Head node successfully created at 192.168.33.10. It is now starting up cassandra via the command line arguments given.
Generating certificate and private key
Starting server at 192.168.33.10
Please wait for the controller to finish pre-processing tasks.

Please wait for AppScale to prepare your machines for use.
AppController just started
Starting up Load Balancer
Run instances: UserAppServer is at 192.168.33.10

Your user account has been created successfully.

Your user account has been created successfully.
Your XMPP username is a@192.168.33.10
Please wait for AppScale to finish starting up.
No app uploaded. Use appscale-upload-app to upload an app later.
The status of your AppScale instance is at the following URL: http://192.168.33.10/status
```

You can upload your Google App Engine applications via `appscale-upload-app`.  See the <a href="http://code.google.com/p/appscale/wiki/AppScale_Tools_Usage">AppScale Tools wiki</a> for detailed usage instructions.

## Shutting Down AppScale and Terminating your Instance

Shut down your AppScale deployment with `appscale-terminate-instances`. See the <a href="http://code.google.com/p/appscale/wiki/AppScale_Tools_Usage">AppScale Tools wiki</a> for detailed usage instructions.

To shut down your VM use <tt>vagrant halt</tt> to halt the VM (keeps the vagrant environment) or <tt>vagrant destroy</tt> to terminate the VM and clean up the environment.  In either case use <tt>vagrant up</tt> to restart your VM.

## Advanced Usage

If you want to start more than one VM on your laptop and deploy AppScale over them, you can do so using <a href="http://vagrantup.com/v1/docs/multivm.html">these instructions</a>. Make sure that you give each VM a different hostonly IP address.  Then add a line for each of your additional VM IP addresses under a <it>:servers</it> line in your ~/appscale-tools/bin/ips.yaml file in the instructions above.  For example, if you have four VMs (with IP addresses 192.168.33.10-13), your ips.yaml file would contain:

```
--- 
:controller: 192.168.33.10
:servers: 
- 192.168.33.11
- 192.168.33.12
- 192.168.33.13
```

## Getting Help
If you run into any problems, please send an email to us via the <a href="https://groups.google.com/forum/?fromgroups#!forum/appscale_community">AppScale Community</a> group.