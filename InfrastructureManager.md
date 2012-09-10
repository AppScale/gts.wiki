### **Executive Summary:** Starts and terminates virtual machines in supported Infrastructure-as-a-Services.

### Why do we need it?

### What does it do, and how does it do it?

### When does it do it?

In response to an AppController or NeptuneManager asking for virtual machines to be started or terminated.

### Where does it do it?

An InfrastructureManager runs on each node within an AppScale deployment.

Code for the InfrastructureManager can be found in `appscale/InfrastructureManager`. The main InfrastructureManager daemon is called `infrastructure_manager.rb`, and the SOAP server that exposes its methods is found in `infrastructure_manager_server.rb`.