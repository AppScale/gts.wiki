# Deploying AppScale on VirtualBox

AppScale can deploy on VirtualBox to provide you with a quick, simple way to run AppScale on your laptop. Follow the directions below to deploy AppScale on a single node in VirtualBox, or see a [[YouTube version of these directions|http://www.youtube.com/watch?v=nDH53gDQ_LU]].

## Step 1: Install VirtualBox

Download and install VirtualBox on your host machine using [[these instructions|http://www.virtualbox.org/wiki/Downloads]].

## Step 2: Install Vagrant

Download and install Vagrant on your host machine using [[these directions|http://docs.vagrantup.com/v1/docs/getting-started/index.html]]. In most cases, it's as simple as running:
```
sudo gem install vagrant
```

## Step 3: [[Download the AppScale VirtualBox Image|http://download.appscale.com]]

## Step 4: Register the Image with Vagrant 

To register an AppScale virtual machine (VM) with vagrant, execute the following (updating the version numbers as appropriate and specifying the path to the downloaded VM):

```
mkdir -p ~/appscale
cd ~/appscale
vagrant box add appscale1.6.8 http://download.appscale.com/download/AppScale%201.6.8%20VirtualBox%20Image
vagrant init
```

## Step 5: Configure and start your virtual machine

The `vagrant init` command above creates a `Vagrantfile` in the current directory. Next, we need to modify this file to give our VM an IP address that our host machine can access it on. To do this, open `Vagrantfile` and uncomment the line 

```
# config.vm.network :hostonly, "192.168.33.10"
```

which will set your VM's network to 192.168.33.10. Configure your new VM to use the base box you downloaded above

```
config.vm.box = "appscale1.6.8"
```

and set it to use 2 GB of memory:

```
config.vm.customize ["modifyvm", :id, "--memory", 2048]
```

Next, start your AppScale virtual machine, ssh into it, and change the root password:

```
vagrant up
vagrant ssh     # now you're in the VM as the "vagrant" user
sudo -s passwd  # change the root password
exit            # exit out of the VM and back to your local machine
```

## Step 6: Deploy AppScale over the VM

Make sure you have the AppScale tools installed on your local machine. If you don't, [[install the AppScale tools before proceeding|https://github.com/AppScale/appscale-tools/wiki/Installing-the-AppScale-Tools]]. Alternatively, the tools are pre-installed on all AppScale virtual machines in `/root/appscale-tools`. Begin by creating an AppScale configuration file:

```
appscale init cluster
```

You only need to create this configuration file a single time. Modify this file so that only a single virtual machine is used:

```
ips_layout:
  master : 192.168.33.10
  appengine: 192.168.33.10
  database: 192.168.33.10
  zookeeper: 192.168.33.10
```

Next, start AppScale by running:

```
appscale up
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

If you wish, you can navigate to this URL above to see the status of your AppScale deployment. Next, you can deploy Google App Engine applications by running:

```
appscale deploy ~/path-to-your-app
```

And you should see output resembling the following:
```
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

## Step 7: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.