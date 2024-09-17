# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#hardware)
    * [Part 01 - Configuring DHCP-01](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#part-01---configuring-dhcp-01)
    * [Part 02 - Configuring the East-Core-Switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#part-02---configuring-the-east-core-switch)
    * [Part 03 - Setting PCs to retrieve DHCP IP addresses](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#part-03---setting-pcs-to-retrieve-dhcp-ip-addresses)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%903-%E2%80%90-DHCP-Server-in-Packet-Tracer#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/assets/64eda94d-3d0d-4598-b797-984cf10b2568), I continued building from [Lab 03-2](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep), this time enabling DHCP and setting up IP helper addresses so that all PCs on the network could receive IP addresses through DHCP.
![image]()



## Objectives
* Configuring a DHCP server with pools
* Setting IP helper addresses
* Setting PCs to receive IPs through DHCP

## Completing the lab
### Hardware
* Hardware from Labs [02-1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#hardware) and [03-2](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%902-%E2%80%90-Lab-Prep#hardware)
* 1x Copper Straight-Through Cables
* 1x PC-PT

### Part 01 - Configuring DHCP-01
To start, I began by going to my DHCP-01 server. Here I clicked on the services tab and underneath DHCP, I turned DHCP on. I then added a pool for each of my VLANs, setting the default gateway, an address, and the maximum number of users. I used the default server pool for my management VLAN. I made sure to make use of the IP table so that I could properly allocate addresses, subnet masks, and hosts.

![image](https://github.com/user-attachments/assets/ce0c28f8-3cda-4506-8459-c3a97f43bf47)

With DHCP configured, I added a PC to East-Core-Switch, wiring it to the interface FastEthernet0/3. I then double-clicked this PC and then set it to retrieve its IP through DHCP.

![image](https://github.com/user-attachments/assets/4f187c9a-692a-4ffe-9b19-7ea707c8501c)

I next needed to allow other PCs on the network to retrieve an IP through DHCP, by setting up IP helper addresses.

### Part 02 - Configuring the East-Core-Switch

I began by going into the console on my East-Core-Switch. Here I ran the following commands to set up IP helpers to forward DHCP broadcasts to the 

```
# Elevate the console
enable

# enter the configuration terminal
configuration terminal

# Select the VLAN interfaces 100-140, and give it an IP helper address that points towards DHCP-01
int vlan 100
ip helper-address 10.34.100.2


int vlan 110
ip helper-address 10.34.100.2

int vlan 120
ip helper-address 10.34.100.2

int vlan 130
ip helper-address 10.34.100.2

int vlan 140
ip helper-address 10.34.100.2
```

With my IP helper addresses set up, I should be all good to adjust my PCs to retrieve IPs through DHCP.

### Part 03 - Setting PCs to retrieve DHCP IP addresses

I went to each of my PCs, selected desktop, and then IP configuration. Here I set each PC to retrieve an IP through DHCP, which they successfully received.

![image](https://github.com/user-attachments/assets/4635152a-bfc0-4ecb-87a3-1425ed18cc8a)

Finally, I pinged from various PCs on my network to ensure that they were still able to communicate.

![image](https://github.com/user-attachments/assets/253eed88-1a1d-4fee-b6fa-8b7286f46b95)

## Deliverables
My submission can be found [at this link here](https://github.com/user-attachments/files/17028824/Lab.03-3.zip). The packet tracer file was the only deliverable required for this lab.


<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>