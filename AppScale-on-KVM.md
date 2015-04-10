# Deploying AppScale on KVM

You can download the latest AppScale KVM image [here](http://download.appscale.com/).

There are many front-end tools you can use to manage your KVM instances. If you wish to simply use QEMU, the following should work:

    qemu-system-x86_64 -enable-kvm -m 3072 -hda appscale_image-2.2.0-None-1424155789.qcow2

You can log in as the user `ubuntu` with the password `appscale`.

If you wish to make your deployment publicly accessible or set up a multinode deployment, you will need to configure the guest's network. Some common setups are introduced [here](http://www.linux-kvm.org/page/Networking).

For a guide to using your new AppScale deployment, see [Managing Apps, Machines, and Logs](https://github.com/AppScale/appscale/wiki/Managing-Apps%2C-Machines%2C-and-Logs).