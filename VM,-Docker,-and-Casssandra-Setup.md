# Purpose
This wiki is intended to document the process of:
1. Setting up a VM
2. Getting up and running with Docker on a VM
3. Creating a Cassandra Docker container
4. Configuring the NTP server on each of the containers

***
## Setting up a VM
A virtual machine is created in order to isolate the host OS from the docker and Cassandra installations.  Isolating the host OS is important to make sure that any experimental errors do not lead to stability issues of the main machine.  The VM used for this project is the Spring 2018 Edition CU CS Virtual Machine.  Instructions and details for downloading are located [here](https://foundation.cs.colorado.edu/vm/).  The required steps are:

1. Download VMWare Fusion 8 (using authentication key from CS department)
2. Create a new VM by importing the `.ovf` file from the below location into the VMWare software.
> /Users/corymosiman/Desktop/cu-cs-vm-spring18-xfce-x64-v1.0

As specified in the docs, use at least `4 GB RAM, 2 physical cores (dual-core), 64-bit OS, 50 GB HD space.` The VM runs a variant of Ubuntu 16.04 GNU/LINUX called Xubuntu.

You will likely get a pop-up screen as the following:
![](https://github.com/corymosiman12/CSCI_5817_DB_Systems/Images/keyring_password.png)

***
## Getting up and running with Docker on a VM

***
## Creating a Cassandra Docker container

***
## Configuring the NTP server on each of the containers
