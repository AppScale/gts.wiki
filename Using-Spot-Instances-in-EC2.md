## Introduction

AppScale lets you deploy to On-Demand Instances in Amazon EC2, and AppScale 1.6.9 expands this support to also include Spot Instances. Spot Instances cost dramatically less than their On-Demand counterparts (although they often take much longer to acquire), and thus can save you money when deploying AppScale in AWS. This post details how to use this new Spot Instance support within AppScale.

Before continuing, you should be familiar with [[how to deploy AppScale with On-Demand Instances in EC2|https://github.com/AppScale/appscale/wiki/AppScale-on-Amazon-EC2]].

## Spot Instance Support With Automatic Bidding

Spot Instances in EC2 require the user to specify what the maximum price they're willing to pay for the machines is. Choosing a price is a bit of a black art - [[this YouTube video from AWS|http://www.youtube.com/watch?v=WD9N73F3Fao]] talks about when you'd want to bid very low compared to the On-Demand price, near the On-Demand price, and when you'd bid much more than it. In general, the video details a number of AWS customers who bid "whatever everyone else is bidding", which tends to be about 80% less than the On-Demand price (quite a bit of savings!). With this piece of knowledge, we've implemented Spot Instance support in AppScale with what we call "Automatic Bidding". Here, we query the average bid price for the instance type you want to run on, and to avoid market fluctuations resulting in you losing your machines, we bid slightly higher than that (10%, to be specific). All you need to do is set these two variables in your AppScalefile:

```
instance_type: c1.xlarge
use_spot_instances: True
```

Of course, if you don't want to run on an "c1.xlarge" instance, change that to any of the [[instance names on this list|http://aws.amazon.com/ec2/instance-types/]]. Setting "use_spot_instances" to True is the key difference - this tells AppScale that we want to use Spot Instances, and to find out the optimal bid price on your behalf. Let's look at what happens when you start AppScale with "appscale up" as usual:

```
outer-haven:ec2 cgb$ appscale up
Machine image ami-74fa641d does exist
Starting AppScale 1.6.8 over the ec2 cloud.
Secret key is c330ede601b84f538537c37f6c69ea9d
Verifying that keyname appscalecgb212 is not already registered.
Creating key pair: appscalecgb212
Creating security group: appscalecgb212
Starting 1 machines with machine id ami-74fa641d, with instance type c1.xlarge, keyname appscalecgb212, in security group appscalecgb212
Using spot instances
The average spot instance price for a c1.xlarge machine is 0.0825611285266, and 10% more is 0.0908172413793
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Waiting for your instances to start...
Started 1 spot instances in 321 seconds
Please wait for your instance to boot up.
[Errno 61] Connection refused
Waiting for ec2-184-73-112-3.compute-1.amazonaws.com:22 to open
... same as usual ... 
AppScale successfully started!
View status information about your AppScale deployment at http://ec2-184-73-112-3.compute-1.amazonaws.com/status
```

You can see that the average price for a "c1.xlarge" instance when I ran this was $0.08, and that we got our instance with a max bid price of $0.09 - both of these are quite a bit better than the On-Demand price of $0.24! You'll also note that these instances take quite a bit longer to get than their On-Demand equivalent - 321 seconds for the Spot Instance here versus about 30 seconds for an On-Demand Instance.

## Spot Instance Support With Manual Bidding

So that's how we can use Spot Instances in EC2, but what if I want to manually set the max bid price for my instances? We've got you covered there too - just add in one more argument in your AppScalefile:

```
instance_type: m1.large
use_spot_instances: True
max_spot_price: 2.00
```

You'll still pay the market price for your instances, but if that increases, you won't lose your machines (instead, you'll just pay the increased price). The AWS video details this as being useful if you just need extra compute capacity and aren't too concerned with the price (as opposed to our Automatic Bidding scheme, in which we are concerned with price).

## A Caveat

One thing to know about Spot Instances is that when you put in a bid for instances, you're putting in a request for an instance - you aren't guaranteed to get it! If you bid way lower than the market price, you probably won't get an instance (until the market price drops down to your bid price, which could be never). Also, if you bid a reasonable price but Amazon doesn't have the spare capacity available, you won't get your instances. In AppScale, we wait for a maximum of 30 minutes for your Spot Instances to come up. Here's what it looks like when you run AppScale and we can't get you Spot Instances:

```
outer-haven:ec2 cgb$ appscale up
Machine image ami-74fa641d does exist
Starting AppScale 1.6.8 over the ec2 cloud.
Secret key is 1da5fec42dcc43e7993c213201d6529d
Verifying that keyname appscalecgb210 is not already registered.
Creating key pair: appscalecgb210
Creating security group: appscalecgb210
Starting 1 machines with machine id ami-74fa641d, with instance type m1.large, keyname appscalecgb210, in security group appscalecgb210
Using spot instances
The average spot instance price for a m1.large machine is 0.0836421807747, and 10% more is 0.0920063988522
Waiting for your instances to start...
<message repeated a lot of times>
Waiting for your instances to start...
No public IPs were able to be procured within the time limit
```

In this case, we log into the AWS Console, click on "EC2", and then click on "Spot Instances". That shows the reason why we couldn't get Spot Instances - in the example above, it was "Capacity not available". We cancel our Spot Instance Request by clicking "Cancel" so that we don't get the instance (and thus get billed for it).

## Conclusion

So that's a quick writeup on how to have AppScale use Spot Instances instead of On-Demand Instances in Amazon EC2. Since AppScale is open source, you can also change how the Automatic Billing scheme works, if you find that bidding 10% more than average doesn't suit your use case (or you'd like something more complex but still automated). For the adventurous, check out "appscale-tools/lib/agents/ec2_agent.py" and look at "get_optimal_spot_price". In there, you can make it do anything you like, as long as it returns a float (the price to use).