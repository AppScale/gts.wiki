If your virtualized deployment does not start, chances are you have processes running from a previous deployment. Make sure to log into all nodes and run the following:

```
ruby /root/appscale/AppController/terminate.rb
```

You can ignore any of the output of this script. Then verify that no Python, Java, or Ruby processes are running.

