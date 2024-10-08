# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#hardware)
    * [Part 01 - Configure Router 1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#part-01---configure-router-1)
    * [Part 02 - Configure Router 2](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#part-02---configure-router-2)
    * [Part 03 - Configure routing](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#part-03---configure-routing)
    * [Part 04 - Configure PAT on Router 1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#part-04---configure-pat-on-router-1)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#deliverables)
    * [Deliverable 01 - Submit a screenshot of IP NAT Table](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%902-%E2%80%90-NAT-Configuration-%E2%80%90-PAT#deliverable-01---submit-a-screenshot-of-ip-nat-table)

## Overview
In this [lab](https://github.com/user-attachments/assets/add3644f-9fcd-4717-ab35-c7585183e1a5), we worked to set up a basic PAT configuration within Packet Tracer. The goal of this lab was to set up a port address from one outside address to several inside addresses.

## Objectives
* Assigning the gateway of the last address
* Defining inside and outside NAT interfaces
* Creating address pools
* Creating access lists for IP pools
* Assigning pool and access rules to an interface

## Completing the lab
### Hardware
* x6 PC-PTs
* x1 Server-PT
* x2 1841 routers
* x1 2960-24TT switch
* x7 Straight-through cables
* x1 Cross-over cables
* x1 Serial DTE cable

### Part 01 - Configure Router 1

To start the lab I did some basic configuration on Router 1. I did this with the following commands:

```
# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
configure terminal
hostname R1

# Configure the two interfaces
interface fastethernet 0/0
ip address 192.168.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
```

### Part 02 - Configure Router 2

I continued to configure Router 2 by running the following commands:

```
# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
configure terminal
hostname R0

# Configure the two interfaces
interface fastethernet 0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.2 255.0.0.0
no shutdown
exit
```

### Part 03 - Configure routing

Next up I configured the default routing by running the following command on Router 1:

```
# Configure the default routing
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

### Part 04 - Configure PAT on Router 1

Finally, I had to configure Port Address Translation on Router 1. I did this by running the following commands

```
# Set the inside interface
interface fastEthernet 0/0
ip nat inside
exit

# Set the outside interface
interface serial 0/0/0
ip nat outside
exit

# Create a static rule
ip nat inside source static 10.0.0.2 50.0.0.1

# Create a NAT pool named 'test' that 192.168 clients can use. In this case, the pool has only one IP (30.0.0.120)
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
# Create an access list that defines which internal IPs can use the pool
access-list 1 permit 192.168.0.0 0.0.0.255
# Assign pool and access rule to the interface
ip nat inside source list 1 pool test overload
```

After this, I opened up the web browser on PC0 and connected to the web server on 20.0.0.2:

![image](https://github.com/user-attachments/assets/10edbb9a-91a0-4dda-85c4-f7f8afd7eb50)

I then ran the following command to view NAT table:

```
# Show NAT table
show ip nat translations
```

![image](https://github.com/user-attachments/assets/4fa78d77-985b-4bc6-aa9c-d6eed4d61011)

## Deliverables 
My submission can be found [at this link here](https://github.com/user-attachments/files/17295541/Lab.06.2.NAT.Configuration.PAT.pdf).
### Deliverable 01 - Submit a screenshot of IP NAT Table
> This screenshot shows me running the show ip nat translations command to display the IP NAT table:
>
> ![image](https://github.com/user-attachments/assets/10edbb9a-91a0-4dda-85c4-f7f8afd7eb50)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>