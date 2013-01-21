# Deploying AppScale on Amazon EC2

AppScale can deploy on Amazon EC2 to provide you with a quick, simple way to run AppScale on a public cloud. Follow the directions below to deploy AppScale on a single node in EC2, or see a [[YouTube version of these directions|http://www.youtube.com/watch?v=F7VMe59hZns]].

## Step 1: Install the AppScale Tools

You'll need a machine that has the AppScale Tools installed on it to run AppScale. You can either [[install it on your own machine|https://github.com/AppScale/appscale-tools/wiki/Installing-the-AppScale-Tools]] or use `ec2-run-instances ami-0936bd60` to run a single virtual machine that has the AppScale Tools pre-installed on it. If you use a machine in EC2, don't forget to power it off when you're done using it!

## Step 2: Configure and start AppScale

Begin by creating an AppScale configuration file:

```
appscale init cloud
```

You only need to create this configuration file a single time. Modify this file so that only a single virtual machine is used:

```
min: 1
max: 1
```

Also, indicate that you want to use the public AMI that AppScale provides:

```
machine: ami-0936bd60
```

Next, start AppScale by running:

```
appscale up
```

And you should see output resembling the following:

```
ec2 output goes here
```

If you wish, you can navigate to this URL above to see the status of your AppScale deployment. Next, you can deploy Google App Engine applications by running:

```
appscale deploy ~/path-to-your-app
```

And you should see output resembling the following:
```
more output goes here
```

Navigate on your host machine's browser to this address to interact with your app.

## Step 3: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.