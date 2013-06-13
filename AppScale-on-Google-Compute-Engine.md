# Deploying AppScale on Google Compute Engine

AppScale can deploy on Google Compute Engine to provide you with a quick, simple way to run AppScale on a public cloud. Follow the directions below to deploy AppScale on a single node in Compute Engine, or see a YouTube version of these directions.

## Step 1: Create an 'Installed' OAuth2.0 Credential

* Begin by logging into the [[Google APIs Console|https://code.google.com/apis/console]] and click on "Services".
* Make sure that Google Compute Engine is set to "ON".
* Next, click on "API Access".
* Click "Create an OAuth 2.0 client ID", and choose "Installed Application" for the Application Type.
* Make sure that the Installed Application Type is set to "Other" and click "Create Client ID".
* You should see a new entry added called "Client ID for installed applications".
* Click "Download JSON" and note where you download this file.

## Step 2: Upload Your SSH Key to Google Compute Engine

* Log into the [[Google APIs Console|https://code.google.com/apis/console/]] and click on "Google Compute Engine".
* Click on the link that says "new cloud console".
* Click on "Metadata" in the navigation bar, and look for the key named "sshKeys".
* If you don't have a key named "sshKeys", enter in "sshKeys" in the "key" section, and paste your public SSH key (the contents of `~/.ssh/id_rsa.pub`) in the "value" section. Click on "Add Metadata".
* If you do have a key named "sshKeys", copy the value there to your clipboard, delete the value, and create a new value with the contents of your clipboard, and name the key "sshKeys" like before. Then hit the spacebar and paste in your public SSH key. Click on "Add Metadata".
* In a terminal window, run `cp ~/.ssh/id_rsa ~/.ssh/google_compute_engine; cp ~/.ssh/id_rsa.pub ~/.ssh/google_compute_engine.pub`, to copy your SSH key to a location that is used for Google Compute Engine.

** Note that if you now run the AppScale Tools as a different user, you'll have a different SSH key, and will need to follow the directions in Step 2 again. **

## Step 3: Add the AppScale Image to Your Repository

[[Install gcutil|https://developers.google.com/compute/docs/gcutil/]] and confirm that you are able to communicate with Google Compute Engine. Running `gcutil listinstances` is a good way to test this out. Next, add the AppScale 1.7.0 image to your image repository by running:

```
gcutil addimage appscale-1.7.0 gs://appscale-gce-test-3/714e96417393513b00af91cd9ea1750148356edc.image.tar.gz
```

## Step 4: Install the AppScale Tools

You'll need a machine that has the AppScale Tools installed on it to run AppScale. You can either [[install it on your own machine|https://github.com/AppScale/appscale-tools/wiki/Installing-the-AppScale-Tools]] or use `gcutil addinstance appscale-1.7.0` to run a single virtual machine that has the AppScale Tools pre-installed on it. If you use a machine in EC2, don't forget to power it off when you're done using it!

## Step 5: Configure and start AppScale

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
machine: 'appscale-1.7.0'
```

Finally, include your credentials:

```
# You can find this value at https://code.google.com/apis/console under "Project Number"
project: 'your project number'

# Set this to wherever you downloaded your client secrets in Step 1
client_secrets: '~/my_installed_client_secrets.json'
```

Next, start AppScale by running:

```
appscale up
```

And you should see output resembling the following:

```
outer-haven:gce cgb$ appscale up
Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/auth?scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcompute&redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=projectid.apps.googleusercontent.com&access_type=offline

If your browser is on a different machine then exit and re-run this
application with the command-line parameter

  --noauth_local_webserver

Authentication successful.
No handlers could be found for logger "oauth2client.util"
Starting AppScale 1.7.0 over the gce cloud.
Verifying that SSH key exists locally
Starting 1 machines with machine id appscale-gce-test-3, with instance type n1-standard-1, keyname appscalecgb45, in security group appscalecgb45
Waiting for your instances to start...
Started 1 on-demand instances in 39 seconds
Please wait for your instance to boot up.
Root login not enabled - enabling it now.
Log in to your head node: ssh -i /Users/cgb/.appscale/appscalecgb45.key root@173.255.114.30
Copying over local copy of AppScale from ~/appscale
Head node successfully initialized at 173.255.114.30. It is now starting up cassandra.
Copying over deployment credentials
Starting AppController at 173.255.114.30
Please wait for the AppController to finish pre-processing tasks.

Please wait for AppScale to prepare your machines for use.
UserAppServer is at 173.255.114.30
Using default admin username/password
Creating new user account chris@appscale.com
Creating new user account chris@173.255.114.30
Your XMPP username is chris@173.255.114.30
Granting admin privileges to chris@appscale.com
AppScale successfully started!
View status information about your AppScale deployment at http://173.255.114.30/status
```

If you wish, you can navigate to this URL above to see the status of your AppScale deployment. Alternatively, you can see the status of your AppScale deployment via the tools by running `appscale status`, which tells us the following:

```
outer-haven:gce cgb$ appscale status
Status of node at 173.255.114.30:
    Currently using 12.3 Percent CPU and 54.17 Percent Memory
    Hard disk is 44 Percent full
    Is currently: load_balancer, shadow, db_master, zookeeper, login, memcache, taskqueue_master, appengine
    Database is at 173.255.114.30
    Is in cloud: cloud1
    Current State: Preparing to run AppEngine apps if needed
    Hosting the following apps: none

View status information about your AppScale deployment at http://173.255.114.30/status
```

Next, you can deploy Google App Engine applications by running:

```
appscale deploy ~/path-to-your-app
```

And you should see output resembling the following:

```
outer-haven:gce cgb$ appscale deploy ~/sample-apps/python/guestbook
Enter your desired e-mail address: chris@appscale.com
Uploading initial version of app guestbook
We have reserved guestbook for your app
Creating remote directory to copy app into
Tarring application
Copying over application
Please wait for your app to start serving.
Your app can be reached at the following URL: http://173.255.114.30:8080
```

Navigate on your host machine's browser to this address to interact with your app.

## Step 6: Shutting Down AppScale and Terminating your Instance

Shut down your apps and AppScale deployment by running:

```
appscale down
```

which will produce the following:

```
outer-haven:gce cgb$ appscale down
About to terminate instances spawned with keyname appscalecgb45
No handlers could be found for logger "oauth2client.util"
Successfully shut down your AppScale deployment.
```

## Getting Help
If you run into any problems, please send an email to us via the [[AppScale Community|https://groups.google.com/forum/?fromgroups#!forum/appscale_community]] group or join us on #appscale on freenode.