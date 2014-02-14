### Can I run multiple apps on one deployment?
Yes. Make sure you use different app IDs for each application.

### What version of the GAE API do you support?
GAE version 1.8.0. Make sure your Java apps are compiled using this version. The tools will complain upon deployment. Failure to do so will result in weird null pointer exceptions.

### What APIs do you support? What APIs are not supported?
We support datastore, cron, memcache, taskqueue, images, channel, multi-tenancy, xmpp, mail (out bound only), OAuth (client side), URL Fetch, Sockets, cloud endpoints, users, JDO/JDA for Java, and mapreduce.

Backends are not supported (you can run arbitrary code on the VMs). We don't support DISTINCT queries for datastore. We are currently working on getting the Search API (coming soon!). We don't support hosting of different versions (you must upload the app with a different app ID). We do not support modules. We do not support inbound email. Capabilities API is stubbed out to always return true. We do not support the Logs API where you can programmatically download your logs (although we provide tools to easily download the logs). Cloud SQL must be manually set up (install MySQL either on the VMs or some remote location and point your app to this deployment).

### Is it possible to update AppScale?
Yes. Although it may require doing "appscale down; appscale up" to get the new changes in place. If a change has happened to the build script, it may involve updating the new technology (example: A new version of nginx or cassandra). This is approximately 2 to 5 minutes of downtime. You can also do it in place without the downtime, but you better know what you're doing.

### How do I set the number of replicas of my data?
In your AppScale file you can set 
```
n : 1
```
Make sure you have at least these many number of datastore nodes.

### What linux distribution does AppScale run on?
This shouldn't matter since AppScale tries to abstract away lower level details. AppScale runs on Ubuntu Precise and Debian Wheezy. It is simple to port to other debian distributions.

### Can I setup a web domain pointing to my AppScale deployment?
Yes. Set up your CNAME record pointing to the IP address of the machine. Amazon's Route 53 is a great service for doing this.

### Can I setup a static IP for Amazon elastic IPs and GCE static IPs?
Yes. Set them up in the cloud console of your IaaS provider and then you can set them in your AppScalefile.
```
static_ip: '1.2.3.4'
```
### I have a company firewall and can only come in through a certain DNS or IP. How do I set it?
Set login_host in your AppScalefile.

### Is AppScale production ready?
Yes. AppScale has been developed since 2008 when GAE first came out. We've had over 30 releases and have users in production throughout the world.

### What is the largest AppScale deployment run so far?
100 nodes. You don't need this many nodes unless you're running some ridiculously high traffic site. 

### Does AppScale support transactions?
Yes. Both within entity groups and cross entity group. AppScale uses ZK for locking. We have garbage collection for failed transactions.

### What are the timeouts on requests? Can I increase/shorten them?
All URL paths are set to 600 seconds (10 minutes). You can increase them or decrease them via the code (AppController/lib/nginx.rb).

### What languages do you support?
We support all the GAE languages. Python, Java, PHP, and Go.

### Does AppScale generate meta data about my data?
Yes. We generate statistics about namespaces and kinds once a day. Or you can start it in the AppConsole in the AppScale Dashboard.

### What is AppScale written in?
Mostly Python. The controller is written in Ruby which we want to port to Python. There is also some Java, PHP, and Go.

### How do I deploy updates to the AppScale core code without building a new VM?
In you AppScalefile put in a "scp: ~/location_to_your_appscale_dir". Now this will be rsynced to all nodes in your AppScale deployment. If you change the build script (changing underlying technologies), you can still have the nodes run custom commands on boot using "user_commands" in your AppScalefile. 

Example:
```
user_commands:
- 'apt-get install -y htop'
- 'apt-get install -y vim'
```

### How do I change the port that my app responds on from the default 8080?
By default AppScale sets (at least the first) apps to listen on port 8080 for HTTP requests. This can be changed by running the appscale command similarly to how you started your cluster:
`appscale relocate appname 80 443`
The above command sets the application called "appname" to listen to HTTP on port 80 and HTTPs to port 443 (again the standardised ports for HTTP and secure HTTP via SSL respectively).

### My EC2 cluster's "up" command fails to complete by seemingly hanging at "Copying over needed files and starting the AppController on the other VMs"
This is likely caused as a consequence of trying to achieve a system that doesn't lose data when shut down via a secondary disc image. Due to changes in the XEN foundations of Amazon's EC2 since AppScale was originally written the second disc image gets called /dev/xvdc. This causes problems with the 1.11.0 version of the AMI because this AMI expects the second image to appear at /dev/sdc. The fix is a bit involved for the time being, but I've been told that the latest source code has changes which alleviate the problem. Until those changes get rolled into a release, however, you can do the following if you're brave:

1. create a standard ec2 machine using ec2's normal creation procedures based upon the 1.11.0 AMI available in the public repository. (a t1.micro system is fine for this step.)
1. once the system has booted login as ubuntu@your.temporary.system.address.example.com via SSH (Secure SHell).
1. using sudo and your favourite commandline text editor (I use nano), create a file at /sbin/euca-udev with the contents from [Eucalyptus-Scripts github](https://raw.github.com/eucalyptus/Eucalyptus-Scripts/master/euca-udev).
1. run `sudo chmod +x /sbin/euca-dev` to set the file as executable.
1. likewise, create a file called /etc/udev/rules.d/06-euca-udev.rules with the content from [Eucalyptus-Scripts github](https://raw.github.com/eucalyptus/Eucalyptus-Scripts/master/06-euca-udev.rules). This file does not need to be made executable. (this file specifies that when /dev/xvdc is created that the system also run the /sbin/euca-udev program which will tell it to create a link at /dev/sdc which points to the /dev/xvdc device.)
1. create an AMI out of your temporary machine and terminate the machine once it has completed the snapshot.
1. navigate to your appscale directory and edit your `AppScalefile` to insert the new ami number from your snapshot in the previous step in place of the existing ami reference. This will tell appscale to use your customised image which will have the two files above that fix the problem of missing /dev/sdc on bootup.

Alternatively for the 'somewhat brave', but not quite brave enough for the procedure above, I've created an ami in us-east labelled "ami-952e01fc" which, if I've done it right, is available publicly.