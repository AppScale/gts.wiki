## Introduction

We strive to make it really easy to run Google App Engine applications over your virtualized clusters, private clouds, or in public clouds. To do this, we give you a simple tool set, called the AppScale Tools, that will handle starting up App Engine apps for you as well as all the services that they need to run at scale. This post details how to use the AppScale Tools and what functions they provide to administer your AppScale cloud.

Of course, if you run into any problems with the AppScale Tools, feel free to join us on IRC (#appscale on freenode.net) and ask away!

## Making an AppScalefile

The AppScale Tools use a configuration file, that we call an AppScalefile, to let you specify how many machines you want to run over, how to set up API services, and so on. To create an AppScalefile, run "appscale init cloud" if you're deploying over Amazon EC2 or Eucalyptus, or "appscale init cluster" if running over a virtualized cluster. That will create an AppScalefile in the current working directory, which you can edit if you want to change how AppScale is deployed. This produces output similar to the following:

```
outer-haven:two-vms cgb$ appscale init cluster
AppScalefile successfully created! Be sure to customize it for your particular cloud or cluster.
```

## Starting AppScale

Once you've got your AppScalefile set up, you can start a new AppScale deployment by running "appscale up". This produces output similar to the following:

```

```

## Deploying Apps to AppScale

This produces output similar to the following:

```

```

## Removing Apps from AppScale

This produces output similar to the following:

```

```

## Seeing How AppScale is Doing

This produces output similar to the following:

```

```

## Logging into Your AppScale VMs

This produces output similar to the following:

```

```

## Getting Logs from Your AppScale Deployment

This produces output similar to the following:

```

```

## Stopping AppScale

This produces output similar to the following:

```

```

## Conclusion

