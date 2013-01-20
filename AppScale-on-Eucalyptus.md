# Deploying AppScale on Eucalyptus

AppScale can deploy on Eucalyptus to provide you with a quick, simple way to run AppScale on a private cloud. Follow the directions below to deploy AppScale on a single node in Eucalyptus.

## Step 1: Install the AppScale tools

## Step 2: Upload an AppScale image to Eucalyptus

## Step 3: Configure and start AppScale

Begin by creating an AppScale configuration file:

```
appscale init cloud
```

You only need to create this configuration file a single time. Modify this file so that only a single virtual machine is used:

```
min: 1
max: 1
```

Also, indicate that you want to use the EMI of the image you uploaded in Step 2:

```
machine: emi-abcdefgh
```

Next, start AppScale by running:

```
appscale up
```

And you should see output resembling the following:

```
euca output goes here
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

## Step 6: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.