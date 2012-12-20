AppScale 1.6.5 supports the ability to back up your data from an AppScale deployment and inject it into a (possibly different) AppScale deployment at a later time. It does so by modifying the Bulk Loader tool that Google App Engine provides, and is included on all AppScale virtual machines. This example walks through how to use the Bulk Loader to save your data with a sample application.

## Step 1: Start AppScale and Upload Your App

First, start AppScale in the usual fashion. Assuming that you're using a virtualized cluster of machines, that would be:

```
appscale-run-instances -v --ips ips.yaml
```

where our `ips.yaml` file contains information about a four node deployment:

```
---
:controller: 192.168.33.10
:servers:
- 192.168.33.11
- 192.168.33.12
- 192.168.33.13
```

Wait for AppScale to finish starting up, and then upload your Google App Engine applications. Here, we upload the sample `guestbook` application, included with the [[AppScale sample apps|http://github.com/AppScale/sample-apps]]:

```
appscale-upload-app --file ~/sample-apps/python/guestbook
```

Wait for AppScale to begin hosting your application before proceeding. Here, `appscale-upload-app` tells us that our app is running at http://192.168.33.10/apps/guestbook, and visiting this link redirects us to http://192.168.33.10:8080. Note this second URL for later.

## Step 2: Put Some Data In!

Once your application is running in an AppScale deployment, visit the URL provided by `appscale-upload-app` and use your app as usual. For our guestbook application running

## Step 3: Download Your Data

```
./appcfg.py download_data --filename
boo.txt --url=http://192.168.33.2:8080/_ah/remote_api --application guestbook
--kind Greeting --auth_domain appscale --batch_size 12
```

returns the following:

```
/root/appscale/AppServer/google/appengine/tools/dev_appserver_login.py:37: DeprecationWarning: the sha module is deprecated; use the hashlib module instead
  import sha
08:30 PM Downloading data records.
[INFO    ] Logging to bulkloader-log-20121217.203037
[INFO    ] Throttling transfers:
[INFO    ] Bandwidth: 250000 bytes/second
[INFO    ] HTTP connections: 8/second
[INFO    ] Entities inserted/fetched/modified: 20/second
[INFO    ] Batch Size: 12
[INFO    ] Opening database: bulkloader-progress-20121217.203037.sql3
[INFO    ] Opening database: bulkloader-results-20121217.203037.sql3
[INFO    ] Connecting to 192.168.33.2:8080/_ah/remote_api
Please enter login credentials for 192.168.33.2
Email: a@a.a
Password for a@a.a:
[INFO    ] Downloading kinds: ['Greeting']
..
[INFO    ] Have 12 entities, 0 previously transferred
[INFO    ] 12 entities (2360 bytes) transferred in 10.1 seconds
```

## Step 4: Terminate AppScale and Start It Up Fresh

## Step 5: Upload Your Data

```
./appcfg.py upload_data --filename
boo.txt --url=http://192.168.33.2:8080/_ah/remote_api --application guestbook
--kind Greeting --auth_domain appscale --batch_size 12
```

returns the following:

```
root@appscale-image0:~/appscale/AppServer# ./appcfg.py upload_data --filename
boo.txt --url=http://192.168.33.2:8080/_ah/remote_api --application guestbook
--kind Greeting --auth_domain appscale --batch_size 12
/root/appscale/AppServer/google/appengine/tools/dev_appserver_login.py:37: DeprecationWarning: the sha module is deprecated; use the hashlib module instead
  import sha
08:38 PM Uploading data records.
[INFO    ] Logging to bulkloader-log-20121217.203831
[INFO    ] Throttling transfers:
[INFO    ] Bandwidth: 250000 bytes/second
[INFO    ] HTTP connections: 8/second
[INFO    ] Entities inserted/fetched/modified: 20/second
[INFO    ] Batch Size: 12
[INFO    ] Opening database: bulkloader-progress-20121217.203831.sql3
[INFO    ] Connecting to 192.168.33.2:8080/_ah/remote_api
Please enter login credentials for 192.168.33.2
Email: a@a.a
Password for a@a.a:
[INFO    ] Starting import; maximum 12 entities per post
.
[INFO    ] 12 entities total, 0 previously transferred
[INFO    ] 12 entities (2887 bytes) transferred in 11.9 seconds
[INFO    ] All entities successfully transferred
```