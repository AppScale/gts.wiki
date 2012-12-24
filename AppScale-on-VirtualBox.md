# Deploying AppScale on VirtualBox

AppScale can deploy on VirtualBox to provide you with a quick, simple way to run AppScale on your laptop or deskside.  We refer to this machine as the host machine.  We refer to the virtual machines that run on the host machine as VMs. We step through the process of installing the necessary software, instantiating a single VM, and deploying AppScale using a 1-node virtualized deployment configuration using that VM.

## Step 1: Install VirtualBox

Download and install VirtualBox on you host machine using [[these instructions|http://www.virtualbox.org/wiki/Downloads]].

## Step 2: Install Vagrant
```
sudo gem install vagrant
```
or go to http://vagrantup.com/ and download it for your distro.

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

If you still have problems, go to the [[Vagrant web page|http://vagrantup.com/]] and follow the instructions from there for installing Vagrant.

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
sudo -s # change to the root user
passwd # change the 'root' password and remember it
exit  # exit out of the VM and back to your local machine
```

## Step 5: Upload your GAE app to the running instance

Ssh into the VM and execute the mkdir command to make the directory where you will store your apps (we call it myapps in this example):
```
ssh root@192.168.33.10 mkdir /root/myapps 
```

From your host machine, scp your GAE app to the instance and into the 'myapps' you created above:
```
scp -r MyExampleAppDir root@192.168.33.10:/root/myapps
```

## Step 6: Run the AppScale Tools from inside the instance and setup your 1-node cloud configuration.

ssh into the VM (<b>do not use `vagrant ssh`</b> any more as we need to bring down eth0 so as not to confuse the AppScale Tools!). ssh in as root directly and shutdown eth0 (you should stay logged in as direct ssh uses the 192 network which is eth1):
```
ssh root@192.168.33.10 
ifdown eth0
```
If your console freezes, open another terminal window and ssh back into the machine. 

From inside the running VM, setup your AppScale cloud configuration and key:
```
sudo -s
cd /root/myapps 

cat >ips.yaml << EOF
---
:controller: 192.168.33.10
EOF

appscale-add-keypair --ips ips.yaml
```

## Step 7: Deploy AppScale over the VM

```
appscale-run-instances --ips ips.yaml --force -v
```

And you should see output resembling the following:

```
About to start AppScale over a non-cloud environment.
New secret key is ****************************C0nY
Log in to your head node: ssh -i /root/.appscale/appscale.key root@192.168.33.10
{"table"=>"cassandra", "replication"=>"1", "keypath"=>"appscale.key", "keyname"=>"appscale", "hostname"=>"192.168.33.10", "autoscale"=>"true", "ips"=>"", "group"=>"appscale", "appengine"=>"1"}
Head node successfully created at 192.168.33.10. It is now starting up cassandra via the command line arguments given.
Generating certificate and private key
Starting server at 192.168.33.10
Please wait for the controller to finish pre-processing tasks.

Please wait for AppScale to prepare your machines for use.
AppController just started
Starting up Load Balancer
Run instances: UserAppServer is at 192.168.33.10
...
Your user account has been created successfully.
Your XMPP username is a@192.168.33.10
Please wait for AppScale to finish starting up.
No app uploaded. Use appscale-upload-app to upload an app later.
The status of your AppScale instance is at the following URL: http://192.168.33.10/status
```

Navigate on your host machine's browser to this address to see the status of the cloud.
Next upload your app from inside of the running instance:

```
cd /root/myapps
appscale-upload-app --file MyExampleAppDir # replace MyExampleAppDir with the directory name of your GAE app directory that you scp'd
```

And you should see output resembling the following:
```
$ cd /root/myapps # we scp'd a directory called guestbook to 192.168.33.10:/root/myapps from the host earlier

appscale-upload-app --file guestbook

This AppScale instance is linked to an e-mail address giving it administrator privileges.
...
Done starting up AppScale, now in heartbeat mode

Uploading guestbook...
We have reserved the name guestbook for your application.
Creating remote directory to copy app into
Copying over app
Updating AppController
Please wait for your app to start up.

Your app can be reached at the following URL: http://192.168.33.10/apps/guestbook
```

Navigate on your host machine's browser to this address to interact with your app.

## Step 8: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment with `appscale-terminate-instances` from within the running VM. See the [[AppScale Tools wiki|http://code.google.com/p/appscale/wiki/AppScale_Tools_Usage]] for detailed usage instructions.

To shut down your VM use `halt` from inside the VM or from your host machine: `vagrant halt` to halt the VM (keeps the vagrant environment) or `vagrant destroy` to terminate the VM and clean up the environment.  In either case use `vagrant up` to restart your VM.

Once you restart your VM, proceed to step 5 above.


## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group.