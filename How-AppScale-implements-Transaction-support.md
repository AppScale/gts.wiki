## Introduction

AppScale provides support for pluggable databases, allowing users to run their Google App Engine applications with Cassandra as a backing store, and then to switch over to the same app running on HBase or Hypertable. To provide this pluggable database support, we provide a layer of abstraction between the App Server (which can be written in Python, Java, or Go) and the databases, which we call AppDB. This post explains how AppDB provides support for transactions while providing pluggable database support, and how we have extended it to support cross-group (XG) transactions in Google App Engine.

## The Programming Model

The Google App Engine Datastore API lets users write Python, Java, or Go code to save and retrieve data. Let's start off with an example. First, we define a Model, representing a class we want to store in the Datastore:

```
class Counter(db.Model):
  counter = db.IntegerProperty(required=True)
```

Here, our Counter has only one field, `counter`, which is an integer. This isn't a new concept - ORM has been around for a while now, which is why it's nice that Google took this on instead of creating something drastically new. You can make a new Counter in your app by typing:

```
counter = Counter(key_name=key, counter=0) 
```

And this instantiated object is referred to as an Entity. Entities are organized into Entity Groups, so we could implement a [[sharded counter|https://developers.google.com/live/shows/6969158/]] by creating a dozen counters within a single entity group (whose combined value is the current counter value). Standard transactions within Google App Engine operate within a single entity group, so you could operate on your individual counters for one sharded counter within a transaction, but you can't operate on counters for two sharded counters within one transaction.

Now that you know what transactions look like to users, let's talk about how we make them work in AppScale.

## Transaction Support

In AppScale, we want to provide transactions with the same semantics that Google App Engine provides, but for any database that our database-agnostic layer (AppDB) supports. To do this, we need to be able to atomically acquire and release locks, so we leverage [[ZooKeeper|http://zookeeper.apache.org/]] to do this for us.

Let's look at a transaction a user writes and see how this gets converted to calls to our database-agnostic layer. Suppose we have a transaction that gets a counter, increments its value by one, and stores it back in the Datastore:

```
def boo():
  counter1 = Counter.get_by_key_name("key1")
  counter1.counter += 1
  counter1.put()

db.run_in_transaction(boo)
```

This transaction gets reduced into the following steps:

1. BeginTransaction (called when `run_in_transaction` starts)
2. Zero or more Puts, Gets, Queries, or Deletes (called by the user's function).
3. CommitTransaction (called when `run_in_transaction` ends)

## Extending this for Cross-Group Transactions


## Conclusion
