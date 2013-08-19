## Introduction

Perhaps the most requested feature in AppScale is the ability to persist your data across cloud and cluster deployments. AppScale 1.10.0 brings that feature to you, for VirtualBox, EC2, Eucalyptus, and Google Compute Engine deployments. This post details how we support data persistence in general, as well as specifics of persisting your data across each supported cluster or cloud.

## In General...

## Amazon EC2 and Eucalyptus

## Google Compute Engine

## Conclusion and Future Work

This covers how AppScale automatically backs up data to cloud storage systems and uses it in future deployments. One area that we'd love to look into in the future is periodically backing up your data stored in `/opt/appscale` to a cloud storage service like Amazon S3 or Google Cloud Storage and restoring from that (instead of EBS or PD). Alternatively, we'd also like to consider the performance impacts of storing your Google App Engine applications in the Datastore / Blobstore itself, so that it automatically gets replicated across machines (and so that the AppController doesn't have to worry about storing and locating your apps).  We'd love to have an extra set of eyes looking over this, so feel free to join us in [[#appscale on freenode.net|http://webchat.freenode.net/?channels=appscale&uio=d4]] and let us know what you think!