# Deploying AppScale on Eucalyptus

AppScale can deploy on Eucalyptus to provide you with a quick, simple way to run AppScale on a private cloud. Follow the directions below to deploy AppScale on a single node in Eucalyptus.

## Step 1: Install the AppScale tools

## Step 2: Upload an AppScale image to Eucalyptus

#summary An introduction on how to upload images into Eucalyptus

= Introduction =

This document describes how to upload images into Eucalyptus. This guide assumes you already have a fully functional, properly working Eucalyptus cloud deployed and only covers image management and not any other facets of Eucalyptus.

= Obtaining the Software =

* If you are unable to download the image for some reason, you can also build it from scratch with [http://code.google.com/p/appscale/wiki/ImageCreation these directions]. Note that it is a Xen image you will need to build for Eucalyptus, even if internally you have configured Eucalyptus to use KVM to manage images. *

Download !AppScale 1.4 via [http://www.bittorrent.com BitTorrent] from the provided .torrent file (see the Downloads page). It should contain the following:
  * `appscale1.4/root.img`: The !AppScale disk image.
  * `appscale1.4/vmlinuz-2.6.27-7-server`: The kernel image for Linux 2.6.27-7
  * `appscale1.4/initrd.img-2.6.27-7-server`: The ramdisk image for Linux 2.6.27-7

Since you will only need to upload the image to Eucalyptus a single time (and won't need it afterwards), we place it in ~/Desktop for now:

{{{
mv appscale1.4 ~/
}}}


= Uploading the Image into Eucalyptus =

Adding the !AppScale image into Eucalyptus is no different than adding any other image, so our directions for doing so will closely mirror those on the Eucalyptus [http://open.eucalyptus.com/wiki/Documentation page]. Begin by sourcing the `eucarc` file that came with your Eucalyptus admin credentials (if you don't have them, fetch them from `https://<your.cloud.server>:8443/`.
{{{
sudo -s //if you are not root already
source /root/.euca/eucarc
cd ~/Desktop
}}}

Note that you should perform the process that follows only once.  
If for some reason you
need to repeat it, make sure and remove all images from Eucalyptus, and use NEW
bucket names for each of the kernel, initrd, and disk image below. Instructions on removing images from 
Eucalyptus can be found [[here|http://open.eucalyptus.com/wiki/EucalyptusImageManagement_v1.5]].

Also, Eucalyptus will unload the image you give it to /tmp by default. Therefore, if you have /tmp on a separate partition and it is smaller than the size of your !AppScale image (here, about 10GB), it will fill up /tmp and cause Eucalyptus not to function correctly. To get around this, you can use the -d flag when you run bundle-image and specify a different directory that has enough free space to contain the image.

Upload the kernel image to Eucalyptus (specify `arch` to be `x86_64` and respond with `y` to any `Are you sure` questions):

```
euca-bundle-image -i appscale1.6.6/vmlinuz-2.6.27-7-server --kernel true
euca-upload-bundle -b AS-kernel-x86_64.kern-bucket -m /tmp/vmlinuz-2.6.27-7-server.manifest.xml
euca-register AS-kernel-x86_64.kern-bucket/vmlinuz-2.6.27-7-server.manifest.xml
```

If your register command returns with a timeout error, the register still continues. You need to deregister the id (use euca-describe-images to obtain this value), before re-running euca-register again. </b>  If you continue to get timeout messages, remove your images from Eucalyptus, and restart Eucalyptus on your head node. If problems persist, contact the Eucalyptus team for support.

Note the return value from register which is your kernel image id:

```
root@ruby:~# euca-register AS-kernel-x86_64.kern-bucket/vmlinuz-2.6.27-7-server.manifest.xml
IMAGE   eki-C98517F6
```

Remember this kernel image id for later use (here it is `eki-C98517F6`). Next, upload your ramdisk image into Eucalyptus:

```
euca-bundle-image -i appscale1.6.6/initrd.img-2.6.27-7-server --ramdisk true
euca-upload-bundle -b AS-initrd-x86_64.kern-bucket -m /tmp/initrd.img-2.6.27-7-server.manifest.xml
euca-register AS-initrd-x86_64.kern-bucket/initrd.img-2.6.27-7-server.manifest.xml
```

Your output should look similar to what you saw when adding in the kernel image, and again we are primarily concerned with the ramdisk image id. Our output on the register command yielded us a ramdisk image eri-16D118E2:

```
root@ruby:~# euca-register AS-initrd-x86_64.kern-bucket/initrd.img-2.6.27-7-server.manifest.xml
IMAGE   eri-16D118E2
```

If you forget your eki-XXXX and eri-XXXX values, use `euca-describe-images` to obtain them.

Finally, upload the disk image into Eucalyptus and note the disk image id you get back. This step takes significantly longer than the previous steps since the size of the disk image is substantially larger than the kernel and ramdisk images.
Use this command to do so:

```
euca-bundle-image -i appscale1.6.6/root.img --kernel eki-C98517F6 --ramdisk eri-16D118E2

euca-upload-bundle -b AS.img-bucket -m /tmp/root.img.manifest.xml
euca-register AS.img-bucket/root.img.manifest.xml
```

Note the disk image id for later use. Below is our sample output, yielding a disk image id emi-CEDD1083:

```
root@ruby:~# euca-register AS.img-bucket/root.img.manifest.xml
IMAGE   emi-CEDD1083
```

Note that if you have any problems with this section, you should make sure to check the Eucalyptus site to ensure your Euca setup was done properly. After completing these steps, you should now have your image in Eucalyptus and the AppScale machine image (`emi-CEDD1083` above).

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
machine: emi-CEDD1083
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