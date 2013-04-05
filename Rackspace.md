## Step 1: 
Sign up / Sign in to the Rackspace Cloud Control Panel

## Step 2: 
Select “Create Server”

## Step 3: 
Server setup:
  1.  Name server
  1.  Select image “Ubuntu 10.04 LTS (Lucid Lynx)”
  1.  Select size “2GB+ RAM”
  1.  Select “Create Server”



## Step 4: 
Store root server password in a safe and secure place


## Step 5: 
SSH into your newly created cloud server
  1. The SSH link located on the right will launch your default terminal with an SSH session
  1. Accept the RSA key and enter the server’s root password
     Note: You may also SSH into your server by finding the public IP address and using your terminal to create a secure connection. 

## Step 6: 
From the terminal:
```
   apt-get install -y vim git-core
   git clone git://github.com/AppScale/appscale.git
   git clone git://github.com/AppScale/appscale-tools.git
```


## Step 7: 
Once the source files have successfully downloaded, start the build process by navigating to the appropriate directory and initializing the build script:
```
  cd appscale/debian/
  bash appscale_build.sh
  cd ~/appscale-tools/debian
  bash appscale_build.sh
```

You have successfully install AppScale on Rackspace! To initialize AppScale navigate to `~/appscale-tools/bin` and execute command `./appscale init cluster` to create your AppScalefile. Edit your AppScalefile with the appropriate configuration variables save and quit. Run command `./appscale up` and AppScale will automatically deploy with the configuration you supplied. 
