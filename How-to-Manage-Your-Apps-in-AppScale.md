### Uploading an App
```appscale deploy <application directory>```
#### Example:
```appscale deploy /root/sample-apps/python27/guestbook```

### Removing an App
```appscale remove <application_id>```
#### Example:
```appscale remove guestbook```

### Updating your App
The same as uploading a new app!

```appscale deploy <application directory>```

### Moving your App to Port 80 and 443
```appscale relocate <application_id> 80 443```
#### Example:
```appscale relocate guestbook 80 443```

### Downloading App Logs
```appscale logs mylogs```

Your logs will now be in a folder called "mylogs"
