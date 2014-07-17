Monit is a process management tool used throughout AppScale to start and stop processes.

### List processes
To see a summary of processes running on a node, run:

```monit summary```

or, alternatively:

``` monit status```

The latter being more verbose.

### See configuration files
AppScale generates configuration files and places them in /etc/monit/conf.d/. Here you can see the string it looks for to verify a process is still running. If a match is not made, it'll try to restart the process. Previous versions of AppScale used a ruby tool called "god", but it tied processes down to a pid number. Erlang pro