This document describes how to use the bulk uploader and downloader for AppScale. This includes being able to download data from Google App Engine and moving data into AppScale, and vice versa. This feature has been supported since AppScale 1.6.5. To download and upload data in GAE see [[here|https://developers.google.com/appengine/docs/python/tools/uploadingdata]].

##Download Data##
To download entities of a specific kind from AppScale run the following command (either on a VM that has AppScale installed on it, or [[checkout the code on your local machine|https://github.com/AppScale/appscale]]):
```
 $> $APPSCALE_HOME/AppServer/appcfg.py download_data 
                  --filename <output_filename> 
                  --url=http://<ip>:<port>/_ah/remote_api 
                  --application <app_id>
                  --kind <kind>
                  --auth_domain appscale
                  --batch_size <max_batch_size>
```
###Example###
For the guestbook sample application:
```
 $> $APPSCALE_HOME/AppServer/appcfg.py download_data 
                  --filename guestbook_Greeting.dat
                  --url=http://192.168.100.1:8080/_ah/remote_api 
                  --application guestbook
                  --kind Greeting
                  --auth_domain appscale
                  --batch_size 10
```

##Upload Data##
To upload data to your AppScale application:
```
$> $APPSCALE_HOME/AppServer/appcfg.py upload_data 
                  --filename <upload_file>
                  --url=http://<ip>:<port>/_ah/remote_api 
                  --application <app_id>
                  --kind <kind>
                  --auth_domain appscale
```
###Example###
For the sample guestbook application using the download file from the previous example to another deployment of AppScale:
```
$> $APPSCALE_HOME/AppServer/appcfg.py upload_data 
                  --filename guestbook_Greeting.dat
                  --url=http://192.168.55.200:8080/_ah/remote_api 
                  --application guestbook
                  --kind Greeting
                  --auth_domain appscale
```

##Current Limitations##
AppScale does not have application statistics (coming soon!) so you have to specify the entity kind. The lack of statistics means that it does sequential downloading of the entities, so it may take a while if you have a boatload of entities. Parallel downloading will be supported as soon as we get kind statistics.