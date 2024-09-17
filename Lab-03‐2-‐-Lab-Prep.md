# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#hardware)
    * [Part 01 - Configuring DHCP-Server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#part-01---configuring-dhcp-server)
    * [Part 02 - Configuring the East-Core-Switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#part-02---configuring-the-east-core-switch)
    * [Part 03 - Wiring DHCP-Server and testing](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#part-03---wiring-dhcp-server-and-testing)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#deliverables)
    * [Deliverable 01 - Submit a screenshot of a successful ping from DHCP-Server to the router and other IPs on the network.](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#deliverable-01---submit-a-screenshot-of-a-successful-ping-from-dhcp-server-to-the-router-and-other-ips-on-the-network)

## Overview
In this [lab](https://github.com/user-attachments/assets/78d17ffc-954e-4d3a-b63c-8e371f0cc718), we made some brief adjustments to [Lab 02-1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design) to prepare the file for [Lab 03-3](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer), most notably adding and configuring our routers to set up a DHCP server.

## Objectives
* Configuring a server that will serve as our DHCP server.
* Adjusting the East-Core-Switch to prepare for setting up a DHCP server.

## Completing the lab
### Hardware
* [Hardware from the Lab 02-1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#hardware) 
* 1 x Server-PT

### Part 01 - Configuring DHCP-Server

I started by selecting end devices and adding a Server-PT to the left of the East Core Switch naming it `DHCP-Server`. Making use of the [IP Table from Lab 02-1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-01---completing-an-ip-table), I then configured this server giving it an IP address of `10.1.10.2`, a subnet of `255.255.255.0`, and a default gateway of `10.1.10.1`.

![image](https://github.com/user-attachments/assets/37b972d3-4d66-490a-8a72-0783dd0730bb)

With my DHCP-Server placed and set, I configured the East-Core-Switch.

### Part 02 - Configuring the East-Core-Switch

I moved on and set East-Core-Switch's Fast Ethernet 0/3 as an access port on VLAN 1. I did this with the following commands:

```
# Elevate the terminal 
enable

# Enter the configuration terminal
configure terminal

# Select the FastEthernet0/3 interface
interface FastEthernet0/3

# Set interface FastEthernet0/3 as an access port on VLAN 1
switchport access vlan 1

# Exit out of the interface configuration
exit

# Select VLAN 1 and give it an IP address of 10.1.10.1 and a /24 subnet mask
interface vlan 1
ip address 10.1.10.1 255.255.255.0

# Enable the VLAN 1 interface
no shutdown
```

With my switch configured, I went on to wiring the DHCP-Server

### Part 03 - Wiring DHCP-Server and testing

To finish up this lab, I took a copper straight-through cable and wired the DHCP-Server to East-Core-Switch's Fast Ethernet 0/3 port. After this pinged from the DHCP-Server to the East-Core-Switch and a couple of other PCs on the network.

![image](https://github.com/user-attachments/assets/06e589a9-bf1a-4196-bd98-2560b48b0890)


## Deliverables
My submission can be found [at this link here](https://github.com/user-attachments/files/17028955/Lab.03-2.zip).

### Deliverable 01 - Submit a screenshot of a successful ping from DHCP-Server to the router and other IPs on the network.

> This screenshot showcases a successful ping from my DHCP-Server to my East-Core switch, and a couple of other PCs on the network.
>
> ![image](https://github.com/user-attachments/assets/06e589a9-bf1a-4196-bd98-2560b48b0890)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>