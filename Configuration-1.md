In this configuration, all Cassandra nodes are running in a single VM but in different containers.  There are 4 Cassandra nodes instantiated.  Three of them are configured together in a cluster, while the other is a standalone node, similar to the following:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/configuration_1.jpg]]

The following outlines the steps

1. start one cassandra node via: `docker run --name cory_main cassandra:2.1` where cory_main is the name of the container.
2. Make sure main node is running. Then create two other nodes via: 
`docker run --name cory_cass2 -d -e CASSANDRA_SEEDS="$(docker inspect --format='{{ .NetworkSettings.IPAddress }}' cory_main)" cassandra:2.1`.  This points cory_cass2 to cory_main as the seed node.
...
3. Check that the nodes are in a cluster via: `nodetool status`.  It should appear as the following:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/nodetool_status_of_cluster.png]]

4. start another node to use as a cassandra server (separate from cluster) `docker run --name cory_server cassandra:2.1`
5. Need to install iputils into **ALL** nodes to ping: `apt-get update && apt-get install -y iputils-ping`
6. Need to install nano: `apt-get install nano`
7. In the **SERVER**, **DO NOT** change /etc/ntp.conf.  We want this to synchronize to an NTP pool somewhere else.  Make sure the ntp service is started (`service ntp start`) and then check that it is synched to a remote NTP server (`ntpq -p`).  It should list multiple remote NTP servers, with an * denoting the currently subscribed.  Output should look something like:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/server_confirm_ntp.png]]

8. In each of the nodes, configure the /etc/ntp.conf file by commenting out or deleting all server nodes and then adding the ip of the local node as a server (172.17.0.5 in this case), as such:
> ~~pool 0.ubuntu.pool.ntp.org iburst~~  
> ~~pool 1.ubuntu.pool.ntp.org iburst~~  
> ~~pool 2.ubuntu.pool.ntp.org iburst~~  
> ~~pool 3.ubuntu.pool.ntp.org iburst~~  
> `server 172.17.0.5 iburst`
9. Run `service ntp restart` and then `ntpq -p`.  The remote should now have just the ip of the single local server node:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/node_confirm_ntp.png]]

## Read/Write Latencies
Now that the nodes are correctly configured in the cluster, we should be able to use the Cassandra stress tool in order to simulate stress on the cluster and look at read/write latencies.  

1. At the docker CLI, run: `cassandra-stress write n=10000` to simulate 10,000 writes.  
2. By default, `keyspace1` and `standard1` are generated as the keyspace and table names.
2. Then run `nodetool cfhistograms keyspace1 standard1` in order to generate `Read/Write` latencies:
```
Percentile  SSTables     Write Latency      Read Latency    Partition Size        Cell Count
                              (micros)          (micros)           (bytes)                  
50%             0.00             42.00              0.00               NaN               NaN
75%             0.00            103.00              0.00               NaN               NaN
95%             0.00            770.00              0.00               NaN               NaN
98%             0.00           2299.00              0.00               NaN               NaN
99%             0.00           3973.00              0.00               NaN               NaN
Min             0.00              3.00              0.00               NaN               NaN
Max             0.00          88148.00              0.00               NaN               NaN
```
3. Record the write latencies, then repeat for reads.

## Clock Drift
In order to calculate the clock drift, we should be able to just run [these](https://github.com/fwmiller/pylatency) in two docker containers.  I, however, was unable to get these to work...
1. In VM, download and extract `pylatency-master`
2. Copy the server file to the docker container using the VM terminal: `docker cp Downloads/pylatency-master/server.py cory_server:/server.py`
3. Repeat for the client file.
4. Now, easy to run using the docker CLI since python preloaded: `python server.py`

Now, I believe `server.py` should be run using:
```python
HOST = ''   # Symbolic name meaning all available interfaces
PORT = 8888 # Arbitrary non-privileged port
```

Client now needs to connect to the server.  We have a server running in a container running in a VM running on a host...my specific configuration is as follows:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/conf1_ip_diagram.jpg]]

When running `client.py` on Node1 and `server.py` on Node2 (or any of the other nodes), I was unable to get any of the following to work:
```python
HOST = '172.17.0.3' # IP of container
HOST = '172.17.0.1' # IP of VM that container is on
HOST = '10.201.1.18' # internal IP of host machine
HOST = '128.138.65.247' # public IP of host machine
```
After checking network settings on VMWare Fusion, I realized that it was set to share the network adapter with the Mac.  Changing the network to a private virtual network solved the issue.  See photos below for descriptions.
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/VM_network_changes.png]]

`client.py` was run on Node1 using `HOST = '172.17.0.3'`, i.e. the local IP of the Node2 container.  This process was repeated in the following manner:
```
Steps:
In order to determine how clock drift changes from normal conditions to stressed, run python client/server scripts without stressing nodes.  Then, run  two cassandra stress tests, targeting the server (172.17.0.3) and client (172.17.0.2) separately:

readings: Not stress
readings_stressed: cassandra-stress write n=10000 -node 172.17.0.3
readings_stressed2: cassandra-stress write n=10000 -node 172.17.0.2

server.py script can be running on Node2 at all times. Make sure only to run client.py once the cassandra-stress enters its writing phase.  Repeat the above 2x to try to get data consistency.

Then copy readings.csv over to host machine and plot.
```

Baseline clock skew was already generated
## TODO
1. run

***
# Helpful links:
https://ubuntuforums.org/showthread.php?t=862620  
https://blog.rapid7.com/2014/03/17/synchronizing-clocks-in-a-cassandra-cluster-pt-2-solutions/  
https://docs.datastax.com/en/cassandra/2.1/cassandra/initialize/initializeSingleDS.html  
https://www.digitalocean.com/community/tutorials/how-to-run-a-multi-node-cluster-database-with-cassandra-on-ubuntu-14-04  
https://hub.docker.com/_/cassandra/
http://thelastpickle.com/blog/2017/02/08/Modeling-real-life-workloads-with-cassandra-stress.html
https://www.instaclustr.com/deep-diving-into-cassandra-stress-part-1/

# Other Important Information
By default, `cassandra-stress` will generate `keyspace1` as the keyspace and `standard1` or `counter1` as the table. Running `cqlsh> DESCRIBE SCHEMA` after running a cassandra-stress command will show the keyspaces and tables in the cluster.  Sample output is as follows:
```
cqlsh> DESCRIBE SCHEMA

CREATE KEYSPACE keyspace1 WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}  AND durable_writes = true;

CREATE TABLE keyspace1.standard1 (
    key blob PRIMARY KEY,
    "C0" blob,
    "C1" blob,
    "C2" blob,
    "C3" blob,
    "C4" blob
) WITH COMPACT STORAGE
    AND caching = '{"keys":"ALL", "rows_per_partition":"NONE"}'
    AND comment = ''
    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy'}
    AND compression = {}
    AND dclocal_read_repair_chance = 0.1
    AND default_time_to_live = 0
    AND gc_grace_seconds = 864000
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair_chance = 0.0
    AND speculative_retry = 'NONE';

CREATE TABLE keyspace1.counter1 (
    key blob,
    column1 ascii,
    value counter,
    PRIMARY KEY (key, column1)
) WITH COMPACT STORAGE
    AND CLUSTERING ORDER BY (column1 ASC)
    AND caching = '{"keys":"ALL", "rows_per_partition":"NONE"}'
    AND comment = ''
    AND compaction = {'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy'}
    AND compression = {}
    AND dclocal_read_repair_chance = 0.1
    AND default_time_to_live = 0
    AND gc_grace_seconds = 864000
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair_chance = 0.0
    AND speculative_retry = 'NONE';
```
