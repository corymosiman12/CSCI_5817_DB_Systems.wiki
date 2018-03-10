# Purpose
This wiki is intended to document the process of:
1. Setting up a VM
2. Getting up and running with Docker on a VM
3. Creating a Cassandra Docker container
4. Configuring the NTP server on each of the containers

It is mainly based off the following [wiki](https://github.com/sharans003/DatabaseSystems/wiki/Set-up-Docker,-Virtual-Box,-Cassandra-in-Docker).  Thank you `sharans003`.  I added/changed for my tasks specifically and also to document the process for myself to help me learn it better.

***
## Setting up a VM
A virtual machine is created in order to isolate the host OS from the docker and Cassandra installations.  Isolating the host OS is important to make sure that any experimental errors do not lead to stability issues of the main machine.  The VM used for this project is the Spring 2018 Edition CU CS Virtual Machine.  Instructions and details for downloading are located [here](https://foundation.cs.colorado.edu/vm/).  The required steps are:

1. Download VMWare Fusion 8 (using authentication key from CS department)
2. Create a new VM by importing the `.ovf` file from the below location into the VMWare software.
> /Users/corymosiman/Desktop/cu-cs-vm-spring18-xfce-x64-v1.0

As specified in the docs, use at least `4 GB RAM, 2 physical cores (dual-core), 64-bit OS, 50 GB HD space.` The VM runs a variant of Ubuntu 16.04 GNU/LINUX called Xubuntu.  You can change  primary (RAM = volatile) and secondary memory (hard-disk = non-volatile) pretty simply through:

[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/system_settings.png]]

You will likely get a pop-up screen as the following (occurs when `Chrome` tries to open):

[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/keyring_password.png]]

* The default password is `user`.

After the VM is installed, it is now time to install docker.

***
## Getting up and running with Docker on a VM

Docker (a container) is basically a super light-weight VM. Containers are different from a VM in the following ways:
* Containers run in the same OS as the host, while VMs do not
* Containers guarantee full isolation with guaranteed resources, while Docker will isolate processes from each other and allows for many of them to be run on a host.

This [link](https://docs.docker.com/install/linux/docker-ce/ubuntu/#os-requirements) basically provides all the steps required in order to install docker.

### Set up the docker repository on the VM
It is recommended to set up a Docker repo and install from there in order to ease installation and upgrade tasks.  This is done in the following way:  
1. `$ sudo apt-get update`
    * updates the `apt` package index
2. `$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`
    * Allows `apt` to use a repository over HTTPS
3. `$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
    * Add Docker official GPG key
4. `$ sudo apt-key fingerprint 0EBFCD88`
    * Check that fingerprint of key is `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`
    * Output of above should be something like:
    > `pub   4096R/0EBFCD88 2017-02-22`
      `Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88`  
`uid                  Docker Release (CE deb) <docker@docker.com>`  
`sub   4096R/F273FCD8 2017-02-22`

5. `$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
    * Set up stable repository

### Actually install Docker CE
1. `$ sudo apt-get update`
    * updates the `apt` package index
2. `$ sudo apt-get install docker-ce`
    * Install the latest version of Docker CE
3. `sudo docker run hello-world`
    * If successful, should see the following:
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
ca4f61b1923c: Pull complete 
Digest: sha256:083de497cff944f969d8499ab94f07134c50bcf5e6b9559b27182d3fa80ce3f7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://cloud.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/
```

### Manage Docker as a non-root user
As a default, Docker must be run from the root user level, i.e. `sudo`.  This [link](https://docs.docker.com/install/linux/linux-postinstall/) explains how to manage docker as a non-root user and is summarized below:
1. `$ sudo groupadd docker`
    * create the `docker` group
2. `$ sudo usermod -aG docker $USER`
    * add the current user to the `docker` group
3. Restart VM to re-evaluate group membership
4. `$ docker run hello-world`
    * Should produce same output as before, but now doesn't require `sudo`

Congrats - we now have Docker installed!  We can move on to creating a Cassandra Docker container.

***
## Useful Docker commands

| Command                          | Function                                       |
|----------------------------------|------------------------------------------------|
| docker container ls (-a)         | List all running containers (all containers)   |
| docker container start cory_cass1| Start container named cory_cass1               |
| docker container stop cory_cass1 | Graceful stop container named cory_cass1       |
| docker container kill cory_cass1 | Force shutdown of container named cory_cass1   |
| docker container rm cory_cass1   | Remove container named cory_cass1 from machine |
| docker image ls -a               | List all images on this machine                |

***
## Kitematic
Kitematic is a GUI for managing docker containers.  They can easily be started, stopped, and new containers can be added this way as well.  Kitematic can be downloaded [here](https://github.com/docker/kitematic/releases).  Sample of the GUI interfaces is below:
[[https://github.com/corymosiman12/CSCI_5817_DB_Systems/blob/master/Images/kitematic_gui.png]]
***
## Creating a Cassandra Docker Container
Docker is now installed, which is similar to having VMWare Fusion installed.  We still need to create individual `containers`, just like with VMWare Fusion you need to create `VMs`.

1. `$ docker run --name cory_cass1 -d cassandra:2.1`
    * Creates a new docker container. 
    * `-d` specifies to run the container in the background (detached)

Repeat this `n` number of times to get a specific number of Cassandra nodes.

***
## Configuring an NTP Server
Cassandra uses time stamps for consistency, i.e. it serializes write operations by time stamps.  If system clocks in large clusters are not synchronized well, clock-drift will create a major issue in **data consistency**.  Therefore, as stated in the project documentation, we need to setup each of our nodes such that they use the same NTP server....**HOW?**

* ntpd
    * If we want to synchronize system **and also** serve NTP information, an ntp server is required - this is where ntpd comes in.  NTPD stands for Network Time Protocol daemon.  It calculates the drift of the system clock and continuously adjusts it to prevent large corrections that could lead to inconsistent logs for that instance.  

* ntpq
    * A query program used to monitor ntpd operations and determine performance.
    * `ntpq -p` should output something like the following: 
```
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
 0.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 1.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 2.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 3.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.000
 ntp.ubuntu.com  .POOL.          16 p    -   64    0    0.000    0.000   0.000
+test.diarizer.c 216.239.35.4     2 u   33   64  377   30.590    0.409   1.687
+ntp2.wiktel.com 212.215.1.157    2 u   21   64  377   31.598    1.826   0.255
-209-133-217-165 130.207.244.240  2 u   17  128  377   41.947   -2.772   0.725
*srcf-ntp.stanfo .GPSs.           1 u   23   64  377   41.857    1.486  10.511
-208.82.104.205  199.102.46.70    2 u   10  128  377   20.902   -2.021   0.262
```

Most of the following is taken from this [link](https://blog.rapid7.com/2014/03/17/synchronizing-clocks-in-a-cassandra-cluster-pt-2-solutions/) but included here for my own documentation.

The **most important** consideration when configuring NTP daemons with Cassandra clusters is **relative clock drift** among clusters.  If we allow nodes to sync independently to public sources, there will be sub-optimal results.  Desirable properties for synchronization are:
* **Good relative synchronization** - For within cluster synchronization
* **Good absolute synchronization** - Required for communication w/external services or if you have an API
* **Reliability and high availability** - Instance failure / network outages shouldn't affect clock sync
* **Easy to maintain** - Don't want to change configuration on all nodes if single node is added / removed

# Configuration 1 WORKING!!!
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

# Archive
***
 Option 1: Configure Centralized NTP daemon
In this mode, all instances in a cluster will synchronize with a **single core server**, i.e. one clock.  In this setup, this single server is synchronized with external servers, and all nodes in the cluster sync back to this one.

In a VM terminal (not a Docker terminal):
* `$ nano /etc/ntp.conf` - ntp.conf contains configuration parameters for ntp daemon.  The external servers being subscribed to are uncommented and look like: 
```
> Specify one or more NTP servers.
> Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board  
> on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for more information.
> ~~pool 0.ubuntu.pool.ntp.org iburst~~
> ~~pool 1.ubuntu.pool.ntp.org iburst~~  
> ~~pool 2.ubuntu.pool.ntp.org iburst~~  
> ~~pool 3.ubuntu.pool.ntp.org iburst~~  

Removing the above three strikethroughed pools, add the ip address of the server node
> `server <cory_server_IP> iburst` (i.e. 172.17.0.5)
> `server 172.17.0.5 iburst`

`service ntp start/restart` start or restart the ntp service
`ntpq -p` and * shows where the host is currently subscribed
`docker inspect cory_main` shows 
`docker network inspect bridge`



# QUESTIONS
1. Following the above steps, I create `n` Cassandra nodes on a VM, but these nodes aren't connected in any way, i.e. there is no cluster...how to link Cassandra nodes together in a cluster?
2. Once nodes are linked, one of the nodes needs to be configured as an NTP server.  [This](https://blog.rapid7.com/2014/03/17/synchronizing-clocks-in-a-cassandra-cluster-pt-2-solutions/) provides a way to configure a centralized NTP daemon, but I don't actually get how to make it work...?  If the nodes are configured correctly into a cluster, does it work?
3. More to come...
