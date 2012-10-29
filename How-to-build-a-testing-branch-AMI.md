* Start a Lucid image on EC2, make sure it is ESB backed
* Run "sudo apt-get update"
* Run "sudo apt-get install git-core"
* Run "git" to make sure git is installed properly
* Run "git clone git://github.com/AppScale/appscale.git" to check out AppScale code
* Run "cd appscale"
* Run "git fetch origin testing"
* Run "git checkout -b testing origin/testing"
* Run "git clone git://github.com/AppScale/appscale-tools"
* Run "cd appscale-tools"
* Run "git fetch origin testing"
* Run "git checkout -b testing origin/testing"
* Run "sudo bash debian/appscale_build.sh"
* go into the appscale directory and run "sudo bash debian/appscale_build.sh" to build appscale
* Once appscale has built (this can take a while), go to the AWS management console and select your image. Right click your image and choose "Create Image". This will create an AMI based on your running instance. You can see this image on the left panel of the management console under "Images". 

