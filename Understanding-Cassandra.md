# Introduction
## Why was Cassandra developed?

* Developed by Facebook for inbox search and then open-sourced in July 2008
* Data created by applications in recent years became large enough to make SQL database a bottleneck for reads/writes
* Want backend to consist of a distributed system of nodes rather than a centralized point of failure (Cassandra is a masterless architecture)
* Distributed / decentralized database
* Eventually consistent, i.e. doesn't follow principles of ACID
* Distribution design based on Amazon Dynamo, data model based on Google's Bigtable
* Enable extremely fast read / write rates

# Cassandra vs. Relational Database (RD)
* RD ensures consistency with reads/writes, therefore, all users see most current version of data.  This creates significant overhead.
* Not tracking this, but using the concept of `eventual consistency`, Cassandra can significantly increase reads/writes.
* Both use tables as a basic data structure, although structure of tables differs

# Components
From the top level down, Cassandra consists of:
1. **Cluster** - Component containing one or more **data centers**
2. **Data Center** - Collection of **racks**
3. **Rack** - Collection of **servers**
4. **Server** - Collection of **nodes**
5. **Node** - Data storage layer within a server

[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/cassandra_architecture.png]]

# Data Model
## Keyspace
* Top level data structure in Cassandra
* Similar to `schema` in RD, but contains tables, indexes, and other data structures.
* Provides namespace for organizing data
* Defines **replication strategy**
    1. **Simple Replication** - sets number of replicas when all nodes in single data center
    2. **Network Topology Replication** - sets number of replicas when nodes distributed in multiple data centers

## Column Family
Columns are grouped together into sets called column families, which is a container for an ordered collection of rows.  Each row, in turn, is an ordered collection of columns.  Cassandra exposes two types of column families:
1. **Simple Column Family** - Set of columns
2. **Super Column Family** - Column families within column families

# ##TODO
1. Find actual use case implementation.  Understand why there are column families.
2. Understand what a sample row index would be.
3. Go through creating a data model for a Cassandra DB
