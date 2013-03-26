# Deploying AppScale on Amazon EC2

AppScale can deploy on Amazon EC2 to provide you with a quick, simple way to run AppScale on a public cloud. Follow the directions below to deploy AppScale on a single node in EC2, or see a [[YouTube version of these directions|http://www.youtube.com/watch?v=F7VMe59hZns]].

## Step 1: Install the AppScale Tools

You'll need a machine that has the AppScale Tools installed on it to run AppScale. You can either [[install it on your own machine|https://github.com/AppScale/appscale-tools/wiki/Installing-the-AppScale-Tools]] or use `ec2-run-instances ami-74fa641d` to run a single virtual machine that has the AppScale Tools pre-installed on it. If you use a machine in EC2, don't forget to power it off when you're done using it!

## Step 2: Configure and start AppScale

In the machine on which the tools are installed, create an AppScale configuration file:

```
appscale init cloud
```

You only need to create this configuration file a single time. Modify this file so that only a single virtual machine is used:

```
min: 1
max: 1
```

Also, indicate that you want to use the public AppScale AMI:

```
machine: ami-74fa641d
```

Next, start AppScale by running:

```
appscale up
```

And you should see output resembling the following:

```
outer-haven:ec2 cgb$ appscale up
About to start AppScale 1.6.8 over a cloud environment with the ec2 tools with instance type m1.large.
New secret key is ****************************sjQA
Creating security group appscalecgb122
GROUP   sg-e661618e     appscalecgb122  appscalecgb122
Security group appscalecgb122 in place
GROUP                   appscalecgb122
PERMISSION              appscalecgb122  ALLOWS  udp     1       65535   FROM    CIDR    0.0.0.0/0       ingress
GROUP                   appscalecgb122
PERMISSION              appscalecgb122  ALLOWS  tcp     1       65535   FROM    CIDR    0.0.0.0/0       ingress
GROUP                   appscalecgb122
PERMISSION              appscalecgb122  ALLOWS  icmp    -1      -1      FROM    CIDR    0.0.0.0/0       ingress
Ports set for security group appscalecgb122
Reported Public IPs: []
Reported Private IPs: []
ec2-run-instances -k appscalecgb122 -n 1 --instance-type m1.large --group appscalecgb122 ami-74fa641d
run_instances: [RESERVATION     r-0d5af276      839953741869    appscalecgb122
INSTANCE        i-3b26364a      ami-74fa641d                    pending appscalecgb122  0               m1.large        2013-01-21T16:25:49+0000 us-east-1d      aki-88aa75e1                    monitoring-disabled                             ebs                                      paravirtual     xen             sg-e661618e     default false
]
Run instances message sent successfully. Waiting for the image to start up.
[Mon Jan 21 08:25:57 -0800 2013] 2699.999976 seconds left until timeout...
RESERVATION     r-0d5af276      839953741869    appscalecgb122
INSTANCE        i-3b26364a      ami-74fa641d    ec2-184-72-69-81.compute-1.amazonaws.com        ip-10-35-74-80.ec2.internal      pending appscalecgb122  0               m1.large        2013-01-21T16:25:49+0000        us-east-1d      aki-88aa75e1                     monitoring-disabled     184.72.69.81    10.35.74.80                     ebs                     paravirtual      xen             sg-e661618e     default false
BLOCKDEVICE     /dev/sda1       vol-df772aa1    2013-01-21T16:25:53.000Z        true
Reported Public IPs: []
Reported Private IPs: []
[Mon Jan 21 08:26:25 -0800 2013] 2673.713351 seconds left until timeout...
RESERVATION     r-0d5af276      839953741869    appscalecgb122
INSTANCE        i-3b26364a      ami-74fa641d    ec2-184-72-69-81.compute-1.amazonaws.com        ip-10-35-74-80.ec2.internal      running appscalecgb122  0               m1.large        2013-01-21T16:25:49+0000        us-east-1d      aki-88aa75e1                     monitoring-disabled     184.72.69.81    10.35.74.80                     ebs                     paravirtual      xen             sg-e661618e     default false
BLOCKDEVICE     /dev/sda1       vol-df772aa1    2013-01-21T16:25:53.000Z        true
Reported Public IPs: [ec2-184-72-69-81.compute-1.amazonaws.com]
Reported Private IPs: [ip-10-35-74-80.ec2.internal]
Please wait for your instance to complete the bootup process.
Log in to your head node: ssh -i /Users/cgb/.appscale/appscalecgb122.key root@ec2-184-72-69-81.compute-1.amazonaws.com
{"autoscale"=>"true", "max_images"=>"1", "min_images"=>"1", "table"=>"cassandra", "CLOUD_EC2_ACCESS_KEY"=>"****************3ZMQ", "replication"=>"1", "ec2_access_key"=>"****************3ZMQ", "ec2_secret_key"=>"************************************cbH8", "keyname"=>"appscalecgb122", "keypath"=>"appscalecgb122.key", "CLOUD_EC2_CERT"=>"/Users/cgb/.ec2/cert-OH26ZB7WCTHNZ4DKCDOIK3E7SDYF3N5K.pem", "ec2_url"=>nil, "CLOUD_EC2_SECRET_KEY"=>"************************************cbH8", "instance_type"=>"m1.large", "hostname"=>"ec2-184-72-69-81.compute-1.amazonaws.com", "ips"=>"", "machine"=>"ami-74fa641d", "appengine"=>"1", "group"=>"appscalecgb122", "CLOUD_EC2_PRIVATE_KEY"=>"/Users/cgb/.ec2/pk-OH26ZB7WCTHNZ4DKCDOIK3E7SDYF3N5K.pem", "infrastructure"=>"ec2"}
Head node successfully created at ec2-184-72-69-81.compute-1.amazonaws.com. It is now starting up cassandra via the command line arguments given.
Generating certificate and private key
Copying over credentials for cloud
Starting server at ec2-184-72-69-81.compute-1.amazonaws.com
Please wait for the controller to finish pre-processing tasks.
Please wait for the controller to finish pre-processing tasks.

Please wait for AppScale to prepare your machines for use.
Copying over needed files and starting the AppController on the other VMs
Setting up database configuration files
Starting up AppManager
Run instances: UserAppServer is at ec2-184-72-69-81.compute-1.amazonaws.com

Your user account has been created successfully.

Your user account has been created successfully.
Your XMPP username is a@ec2-184-72-69-81.compute-1.amazonaws.com
Please wait for AppScale to finish starting up.
No app uploaded. Use appscale-upload-app to upload an app later.
The status of your AppScale instance is at the following URL: http://ec2-184-72-69-81.compute-1.amazonaws.com/status
```

If you wish, you can navigate to this URL above to see the status of your AppScale deployment. Alternatively, you can see the status of your AppScale deployment via the tools by running `appscale status`, which tells us the following:

```
Status of node at ec2-184-72-69-81.compute-1.amazonaws.com:
    Currently using 7.0 Percent CPU and 21.55 Percent Memory
    Hard disk is 50 Percent full
    Is currently: load_balancer, shadow, db_master, zookeeper, login, memcache, rabbitmq_master, appengine
    Database is at ec2-184-72-69-81.compute-1.amazonaws.com
    Is in cloud: cloud1
    Current State: Preparing to run AppEngine apps if needed
    Hosting the following apps: guestbook
    The number of AppServers for app guestbook is: 1
```


Next, you can deploy Google App Engine applications by running:

```
appscale deploy ~/path-to-your-app
```

And you should see output resembling the following:

```
Preparing to run AppEngine apps if needed

Uploading guestbook...
We have reserved the name guestbook for your application.
Creating remote directory to copy app into
Copying over app

Updating AppController
Please wait for your app to start up.

Your app can be reached at the following URL: http://ec2-184-72-69-81.compute-1.amazonaws.com/apps/guestbook
```

Navigate on your host machine's browser to this address to interact with your app.

## Step 3: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

which will produce the following:

```
About to terminate instances spawned via ec2 with keyname 'appscalecgb122'...
Unable to contact shadow node, shutting down via tools...
INSTANCE        i-3b26364a      running shutting-down
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.