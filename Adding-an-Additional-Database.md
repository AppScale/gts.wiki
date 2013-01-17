AppScale is designed to make it easy to run over different databases. It does so by abstracting away the database itself through two interfaces: one that defines how the database should be started, and one that defines how to save and retrieve data. This document details how these interfaces are defined and how to extend AppScale to support a new database via an example (which we will call `mydb`).

*Tip: In addition to these directions, check out how we implement support for HBase (appscale/AppDB/hbase), Hypertable (appscale/AppDB/hypertable), and Cassandra (appscale/AppDB/cassandra) for best practices when adding support for your database. *

## Step 1: Tell AppScale How to Configure, Start, and Stop Your Database

Begin by creating a directory in AppDB named after your database:

```
mkdir appscale/AppDB/mydb
```

Next, create a file in that directory named `mydb_helper.rb`. This Ruby file needs to define the following functions:


`get_uaserver_ip()`

`get_db_ports()`

`has_soap_server?()`

`setup_db_config_files(master_ip, slave_ips, creds)`

`start_db_master()`

`start_db_slave()`

`stop_db_master()`

`stop_db_slave()`

## Step 2: Tell AppScale How to Read and Write to Your Database

Begin by creating an empty `__init__.py` file in your app's interface directory:

```
touch appscale/AppDB/mydb/__init__.py
```

Next, create a file named `mydb_interface.py` and create a class called MyDBBoo that subclasses `AppDBInterface`. Be sure to import that interface from [[dbinterface_batch|https://github.com/AppScale/appscale/blob/testing/AppDB/dbinterface_batch.py]] and not the older, slower dbinterface. Next, implement the following methods for your database:


`batch_get_entity(self, table_name, row_key, column_names)`

`batch_put_entity(self, table_name, row_key, column_names, cell_values)`

`batch_delete(self, table_name, row_keys, column_names=[])`

`delete_table(self, table_name)`

`range_query(self, table_name, column_names, start_key, end_key, limit, offset=0, start_inclusive=True, end_inclusive=True, keys_only=False)`

`create_table(self,table_name, column_names)`

## Step 3: Tell the AppScale Tools About Your Database

To prevent users from running with a misspelled database name, the AppScale Tools only let users run databases that match a whitelist. Open up `appscale-tools/lib/common_functions.rb` and change this line:

```
VALID_TABLE_TYPES = ["hbase", "hypertable", "mysql", "cassandra"]
```

to include your database:

```
VALID_TABLE_TYPES = ["hbase", "hypertable", "mysql", "cassandra", "mydb"]
```

You then will be good to go when you execute `appscale-run-instances` or `appscale up` with your new database name specified!

## Step 5: Send Us a Pull Request!

Once you have your new database automatically started and installed on AppScale virtual machines, send us a pull request in a branch that details what database you've added support for and why it's awesome, and we'll review it and (assuming it works for us) accept it!