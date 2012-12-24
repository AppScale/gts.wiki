# Deploying AppScale on VirtualBox

AppScale can deploy on VirtualBox to provide you with a quick, simple way to run AppScale on your laptop or deskside.  We refer to this machine as the host machine.  We refer to the virtual machines that run on the host machine as VMs. We step through the process of installing the necessary software, instantiating a single VM, and deploying AppScale using a 1-node virtualized deployment configuration using that VM.

## Step 1: Install VirtualBox

Download and install VirtualBox on you host machine using [[these instructions|http://www.virtualbox.org/wiki/Downloads]].

## Step 2: Install Vagrant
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

## Step 3: Download an AppScale virtual machine
Vagrant uses a base box to create VMs. Run the commands below in an appscale directory to download an Ubuntu 10.04 Lucid 64-bit box and the AppScale virtual machine (VM).  Note that this may take awhile depending on your network connectivity. Following this, we initialize vagrant to create the VM configuration in this directory.

```
mkdir -p ~/appscale
cd ~/appscale
vagrant box add appscale1.6.4 http://appscale.cs.ucsb.edu/appscale_files/appscale1.6.4.box
vagrant init
```

Verify that you have the correct box setup via:

```
to check:
$ vagrant box list
appscale1.6.4
```

## Step 4: Configure and start your virtual machine

The `vagrant init` command above creates a `Vagrantfile` in the current directory (`~/appscale` in this example). Next, we need to modify this file to give our VM an IP address that our host machine can access it on. To do this, open `Vagrantfile` and uncomment the line `# config.vm.network :hostonly, "192.168.33.10"` to set your VM's network to 192.168.33.10.  Note that you will not be able to ssh into the VM from outside of this local physical machine but you will have a network out and to other VMs (if any) that are running on this machine.

Also change the line `config.vm.box = "base"` to be `config.vm.box = "appscale1.6.4"` in Vagrantfile.

Next, start your AppScale virtual machine, ssh into it, and change the root password:

```
vagrant up
vagrant ssh  # now you're in the VM as the 'vagrant' user
sudo -s passwd # change the 'root' password and remember it
exit  # exit out of the VM and back to your local machine
```

## Step 5: Install the AppScale Tools, put them in your path, and setup your 1-node cloud configuration
On your host machine:
```
mkdir -p ~/appscale
cd ~/appscale
git clone git://github.com/AppScale/appscale-tools.git
export PATH=~/appscale/appscale-tools/bin:$PATH
```
Next, set up your AppScale deployment configuration to use this VM:
```
cat >ips.yaml << EOF
---
:controller: 192.168.33.10
EOF
```
Next, set up SSH keys between your host machine and your VM. To do that, just run:
```
./appscale-add-keypair --ips ips.yaml
```
This step will ask you for the root password on your VM which you set up earlier.

## Step 6: Deploy AppScale over the VM

```
appscale-run-instances --ips ips.yaml --force -v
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

Once AppScale has started, you can upload your Google App Engine applications via `~/appscale/appscale-tools/appscale-upload-app`.  See the [[AppScale Tools wiki|http://code.google.com/p/appscale/wiki/AppScale_Tools_Usage]] for detailed usage instructions.

## Step 8: Shutting Down AppScale and Terminating your Instance

Shut down your AppScale deployment with `~/appscale/appscale-tools/appscale-terminate-instances`. See the [[AppScale Tools wiki|http://code.google.com/p/appscale/wiki/AppScale_Tools_Usage]] for detailed usage instructions.

To shut down your VM use `vagrant halt` to halt the VM (keeps the vagrant environment) or `vagrant destroy` to terminate the VM and clean up the environment.  In either case use `vagrant up` to restart your VM.

## Advanced Usage

If you want to start more than one VM on your laptop and deploy AppScale over them, you can do so using [[these instructions|http://vagrantup.com/v1/docs/multivm.html]]. Make sure that you give each VM a different hostonly IP address.  Then add a line for each of your additional VM IP addresses under a `:servers` line in your ~/appscale-tools/bin/ips.yaml file in the instructions above.  For example, if you have four VMs (with IP addresses 192.168.33.10-13), your ips.yaml file would contain:

```
--- 
:controller: 192.168.33.10
:servers: 
- 192.168.33.11
- 192.168.33.12
- 192.168.33.13
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group.