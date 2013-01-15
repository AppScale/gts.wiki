Welcome to the AppScale wiki! We're in a bit of a transition period from our older docs on [Google Code](http://code.google.com/p/appscale/w/list), but here's a list of what we've got hosted here:

[[How to Contribute|Contribute!]]

[[Building a Ubuntu Lucid Image]]

[[Installing AppScale from source on GitHub]]

Running AppScale on:
* [[VirtualBox|AppScale-on-VirtualBox]]

Learn about AppScale core components:
* [[AppController]]
* [[NeptuneManager]]
* [[InfrastructureManager]]
* [[UserAppServer]]
* [[ProtocolBufferServer]]
* [[AppDB]]

[[How AppScale implements the Google App Engine APIs]]

[[Extending AppScale to Run Arbitrary Code]]

[[Feature Wish List|Wish-List]]

[[Troubleshooting]]

People:
* [[Chris Bunch]]
* [[Navraj Chohan]]
* [[Hannah Anderson]]
* [[Hiranya Jayathilaka]]

[[IRC Meeting Notes]]

***

# For the Upcoming Release:

Issues Slated for Fixing in AppScale 1.6.6 (due on 01/21/12)
* [[Support Python 2.7 Google App Engine apps|https://github.com/AppScale/appscale/pull/200]] (merged into appscale/testing)
* [[Fix ACID transaction support|https://github.com/AppScale/appscale/pull/234]] (merged into appscale/testing)
* Fix AppScale to enable AppInventor to run (merged into appscale/testing)
* [[Enable dynamically adding single role nodes to AppScale|https://github.com/AppScale/appscale/issues/61]] [[(pull request closed)|https://github.com/AppScale/appscale/pull/163]]
* Gather logs automatically if tools fail [[(pull request closed)|https://github.com/AppScale/appscale-tools/pull/68]](merged into appscale/testing)
* [[SSL support for Google App Engine apps|https://github.com/AppScale/appscale/pull/229]] (merged into appscale/testing)
* RESTful test app for Python and Java - [[created at appscale/hawkeye|https://github.com/AppScale/hawkeye]]
* Update admin and status pages with new UI (pushed to next sprint)
* Fix bulk loader to work if batch size < total number of entities (merged into appscale/testing)
* Java Task Queue retry (merged into appscale/testing)
* Investigate XG transaction support in AppScale (done)
* [[Cookies do not get created in VirtualBox deployments|https://github.com/AppScale/appscale/issues/220]] [[(pull request closed)|https://github.com/AppScale/appscale/pull/221]](merged into appscale/testing)
* [[Cookies do not get deleted in Eucalyptus deployments|https://github.com/AppScale/appscale/issues/79]] [[(pull request closed)|https://github.com/AppScale/appscale/pull/223]](merged into appscale/testing)
* [[AppController does not revive properly|https://github.com/AppScale/appscale/issues/33]] [[(pull request closed)|https://github.com/AppScale/appscale/pull/215]](merged into appscale/testing)

Release Status:
* In QA

***

## For Old Releases:

Issues Fixed in AppScale 1.6.5 (due on 12/18/12)
* [[Update Java AppServer to 1.7.3|https://github.com/AppScale/appscale/issues/138]] (merged into appscale/testing)
* [[Update Python AppServer to 1.7.3|https://github.com/AppScale/appscale/issues/139]] (merged into appscale/testing)
* [[Make bulkloader work with AppScale|https://github.com/AppScale/appscale/issues/140]] (merged into appscale/testing)
* [[AppScale fails to start if eth0's IP is not externally accessible|https://github.com/AppScale/appscale/issues/143]] (merged into appscale/testing)
* [[NeptuneManager no longer starts up correctly|https://github.com/AppScale/appscale/issues/146]] (merged into appscale/testing)
* [[AppController should validate AppScale version|https://github.com/AppScale/appscale/issues/148]] (merged into appscale/testing)
* [[Firewall needs to be on|https://github.com/AppScale/appscale/issues/153]] (merged into appscale/testing)
* [[Hypertable does not start when db_master != node1|https://github.com/AppScale/appscale/issues/158]] (merged into appscale/testing)

Release Status:
* Released!
* [[Xen|http://appscale.cs.ucsb.edu/appscale_files/appscale-1.6.5-xen.tar.gz]], [[KVM|http://appscale.cs.ucsb.edu/appscale_files/appscale-1.6.5-kvm.tar.gz]], and [[Eucalyptus 3|http://appscale.cs.ucsb.edu/appscale_files/appscale-1.6.5-euca.tar.gz]] images available
* Public EC2 ami is ami-0d21ac64

Issues Fixed in AppScale 1.6.4 (due on 11/21/12):
* [[Update Java AppServer to 1.7.2.1|https://github.com/AppScale/appscale/pull/83]] (merged into appscale/testing)
* [[Python AppServer leaks memory|https://github.com/AppScale/appscale/pull/82]] (merged into appscale/testing)
* [[InfrastructureManager is not using given user's credentials|https://github.com/AppScale/appscale/issues/18]] (merged into appscale/testing)
* [[AppController crashes if it can't determine its own IP address|https://github.com/AppScale/appscale/issues/84]] (merged into appscale/testing)
* [[Failure to delete app data from ZooKeeper prevents app removal|https://github.com/AppScale/appscale/issues/77]] (merged into appscale/testing)
* [[Uploading apps via web UI doesn't work|https://github.com/AppScale/appscale/issues/90]] (caused by [[issue #20 in appscale-tools|https://github.com/AppScale/appscale-tools/issues/20]], with fix merged into appscale-tools/testing)
* [[Removed sisyphus from code base|https://github.com/AppScale/appscale/pull/95]] (merged into appscale/testing)
* [[New builds fail due to Rake error|https://github.com/AppScale/appscale/issues/100]] (merged into appscale/testing)
* [[AppScale lite - selectively build one database into AppScale instead of all of them|https://github.com/AppScale/appscale/pull/121]]
* [[Datastore v2, with scalable query support|https://github.com/AppScale/appscale/pull/89]]

Release Status:
* All issues above fixed, merged into appscale/testing
* Testing done on Xen, Euca3, EC2
* Building public AMI (ami-cfdc5aa6)
* Released on 11/20/12

Issues Fixed in AppScale 1.6.3 (due on 10/31/12):
* [[Autoscaler scales down when --appengine is used|https://github.com/AppScale/appscale/issues/43]]
* [[AppController crashes in response to failed ZooKeeper operations|https://github.com/AppScale/appscale/issues/47]]
* [[Python applications should start even if rabbitmq fails to start|https://github.com/AppScale/appscale/issues/62]]
* [[Bad applications crash appscale|https://github.com/AppScale/appscale/issues/57]]

Release Status: 
* All issues above fixed, merged into appscale/testing
* Golden Commit Picked (3f957d034d5d0017526393010c97e01b9d6e80d0)
* Testing done on Xen, Euca3, EC2
* Building public AMI (done)
* Released on 10/31/12