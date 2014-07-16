Executive Summary: Configures and deploys queues on top of RabbitMQ and Celery as needed for the Google App Engine TaskQueue API.

Why do we need it?
--------
Google App Engine applications sometimes require doing background workers. The AppTaskQueue component allows for an application to enqueue a worker into RabbitMQ/Celery to be done asynchronously, either right away, or with a given ETA. 

What does it do, and how does it do it?
--------
It is a REST based service that receives requests from different application servers. Requests are sent in protocol buffer serialization. The primary request is "Add", where a new task is added to be run by the system. 

When does it do it?
--------
Whenever an application does a call to the TaskQueue API.

Where does it do it?
--------
AppTaskQueue runs on any node which has a taskqueue role, whether it be a master or a slave.

Developer stuff
--------
AppTaskQueue code is written in Python, although the start scripts for the REST server (taskqueue_server.py) and RabbitMQ are in Ruby. Celery processes are started for each new queue, and by default there is always at least one default queue for each application. The code can be found in appscale/AppTaskQueue. The high level web service is taskqueue_server.py and runs on port 64839. 

Tests are written with test/unit and flexmock. They can be found in appscale/AppTaskQueue/test/unit. You can go into this directory and run "nosetest" to run just the tests for this component.