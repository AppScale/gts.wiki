# Deploying AppScale on Google Compute Engine

AppScale can deploy on Google Compute Engine to provide you with a quick, simple way to run AppScale on a public cloud. Follow the directions below to deploy AppScale on a single node in Compute Engine, or see a YouTube version of these directions.

## Step 1: Create an 'Installed' OAuth2.0 Credential

## Step 2: Add the AppScale Image to Your Repository

## Step 3: Install the AppScale Tools

You'll need a machine that has the AppScale Tools installed on it to run AppScale. You can either [[install it on your own machine|https://github.com/AppScale/appscale-tools/wiki/Installing-the-AppScale-Tools]] or use `gcutil addinstance appscale1.7.0` to run a single virtual machine that has the AppScale Tools pre-installed on it. If you use a machine in EC2, don't forget to power it off when you're done using it!

## Step 4: Configure and start AppScale

In the machine on which the tools are installed, create an AppScale configuration file:

```
appscale init cloud
```

You only need to create this configuration file a single time. Modify this file so that only a single virtual machine is used:

```
min: 1
max: 1
```

Specify that you want to use Google Compute Engine:

```
infrastructure: 'gce'
```

Also, indicate that you want to use the AppScale machine image you added:

```
machine: appscale-1.7.0
```

Finally, include your credentials:

```
project: 'your alphanumeric project number'

client_secrets: '~/my_installed_client_secrets.json'
```

Next, start AppScale by running:

```
appscale up
```

And you should see output resembling the following:

```

```

If you wish, you can navigate to this URL above to see the status of your AppScale deployment. Alternatively, you can see the status of your AppScale deployment via the tools by running `appscale status`, which tells us the following:

```
outer-haven:ec2 cgb$ appscale status
```


Next, you can deploy Google App Engine applications by running:

```
appscale deploy ~/path-to-your-app
```

And you should see output resembling the following:

```
outer-haven:ec2 cgb$ appscale deploy ~/sample-apps/python/guestbook
Enter your desired e-mail address: chris@appscale.com
```

Navigate on your host machine's browser to this address to interact with your app.

## Step 5: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

which will produce the following:

```
outer-haven:ec2 cgb$ appscale down
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.