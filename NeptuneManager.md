### **Executive Summary:** Configures and deploys services needed to run Neptune jobs.

### Why do we need it?

The Neptune programming language allows users to dictate that pieces of code should be run "in the cloud", alleviating the need to install packages locally and configure services needed to run complex frameworks (e.g., NFS or Lustre for MPI jobs). This simplification in the user's code requires a corresponding increase in complexity in AppScale, so a specialized daemon is required that can run Neptune jobs without user administration. The NeptuneManager fulfills this role.

### What does it do, and how does it do it?

The NeptuneManager examines tasks to run and for each task, acquires virtual machines, configures any needed services, deploys them, runs the user's code, and then stores the output of that code (its standard out, standard err, and metadata) in a supported datastore. "HPC-style" tasks, including MPI, UPC, X10, KDT, and Hadoop MapReduce, can store their output to anything that conforms to the Amazon S3 API (Amazon S3, Google Cloud Storage, Eucalyptus Walrus), while "MEDEA-style" tasks can be written in any programming language and use a wider variety of storage, compute, and queue services. MEDEA-style tasks can be written in any programming language with an executable installed on the AppScale virtual machine image, with the following languages tested thus far:
* Ada
* bash
* C
* C# (via Mono)
* Erlang
* Fortran
* Go
* Haskell
* Java
* O'Caml
* Python
* Ruby
* Scala

Users can install additional language runtimes or libraries to make them available to MEDEA-style tasks (simply call them in a bash script). One such framework we preinstall is [[StochKit|http://sourceforge.net/projects/stochkit/]], a C++ framework for biochemical simulations via the Stochastic Simulation Algorithm.

### When does it do it?

In response to SOAP requests from the Neptune programming language.

### Where does it do it?

An NeptuneManager runs on each node within an AppScale deployment, and changes the services that it runs:
* Once when it initially is started (when no other services are running).
* In response to a request to start or stop a service from another NeptuneManager.

### Developer stuff

The NeptuneManager is written in Ruby, and its code can be found in `appscale/Neptune`. The main NeptuneManager daemon is called `neptune_manager.rb` (name originating the Roman god, who is awesome), and the SOAP server that exposes its methods is found in `neptune_manager_server.rb`.

Tests are written with test/unit and flexmock. Run the current unit test suite from `appscale` with `rake neptunemanager:test`.