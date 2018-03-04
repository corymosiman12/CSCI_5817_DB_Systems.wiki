# Purpose
This wiki is intended to document the process of:
1. Setting up a VM
2. Getting up and running with Docker on a VM
3. Creating a Cassandra Docker container
4. Configuring the NTP server on each of the containers

It is mainly based off the following [wiki](https://github.com/sharans003/DatabaseSystems/wiki/Set-up-Docker,-Virtual-Box,-Cassandra-in-Docker).  I added/changed for my tasks specifically and also to document the process for myself to help me learn it better.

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
## Creating a Cassandra Docker container
Docker is now installed, which is similar to having VMWare Fusion installed.  We still need to create individual `containers`, just like with VMWare Fusion you need to create `VMs`.


***
## Configuring the NTP server on each of the containers
