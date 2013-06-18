A write to the datastore is more involved than just storing an objection into Cassandra (we use Cassandra for this document but is interchangeable with other BigTable technologies such as Hypertable and HBase). Additional steps must take place for query functionality and transaction semantics. This article explains the procedures that take place every time an application does a put() call within an application.

## Entity Group Locking
The programming model within AppScale consists of entity groups, where entities are programmatically assigned to groups. By default all entities are in their own entity group but newly created entities can specify parent entities. Once a relationship is established, updates happen atomically to entity groups. Locks are acquired to prevent concurrent writes to the same entity group. 

[[ZooKeeper|http://zookeeper.apache.org] is used for atomic locks, [[transaction ID allocation|https://github.com/AppScale/appscale/blob/testing/AppDB/datastore_server.py#L2187]], transaction status tracking, and sequential counters for entity [[ID allocation|https://github.com/AppScale/appscale/blob/testing/AppDB/datastore_server.py#L712]].

## Transaction Setup
If the lock was [[acquired|https://github.com/AppScale/appscale/blob/testing/AppDB/zkappscale/zktransaction.py#L683]] from ZooKeeper, [[a new transaction ID is attained from ZooKeeper|https://github.com/AppScale/appscale/blob/testing/AppDB/zkappscale/zktransaction.py#L476]] as well. A [[fetch|https://github.com/AppScale/appscale/blob/testing/AppDB/datastore_server.py#L580]] in Cassandra is done on the entity key to see if the entity existed before. The entity is stored along side with its transaction version. If the entity did exist before the transaction version is [[registered with ZooKeeper|https://github.com/AppScale/appscale/blob/testing/AppDB/datastore_server.py#L658]] to know what version to rollback to if the current on-going transaction fails.

## Indexes, Journals, and Entity Tables
If a previous version of the entity existed, the indexes associated with that entity are deleted from three different tables: Ascending, Descending, and the Kind table. The tables enable the ability to scalably query for entities based on their type or properties, where each index is a reference to a key in the Entity Table. The Entity Table stores entities with the row key built based on an entity's group allowing for ancestor queries. We have a descending table where the property values are lexicographically reversed because BigTable only allows scans in ascending order. The Kind Table has the row key flip the ancestry order to allow for kind queries.

After old indexes are deleted, the serialized entity is stored in the Entity table and the Journal table (the journal key is the entity key with the transaction ID appended). New indexes are [[updated|https://github.com/AppScale/appscale/blob/testing/AppDB/datastore_server.py#L446]] upon successfully updating those tables. Entity and Journal updates are done in parallel, as are the index updates to minimize latency.

# Transaction Wrap Up
The lock for the entity group is [[released|https://github.com/AppScale/appscale/blob/testing/AppDB/zkappscale/zktransaction.py#L770]] after the previous steps have successfully finished. Meta data from ZooKeeper is cleaned up in this step.

# References
1. [[How AppScale implements Transaction support|https://github.com/AppScale/appscale/wiki/How-AppScale-implements-Transaction-support]]
2. [[Life of a Datastore Write in Google App Engine||https://developers.google.com/appengine/articles/life_of_write]]