# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#hardware)
    * [Part 01 - Completing an IP table](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-01---completing-an-ip-table)
    * [Part 02 - Packet Tracer Edge Switches Configuration](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-02---packet-tracer-edge-switches-configuration)
    * [Part 03 - Configuring end-user devices](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-03---configuring-end-user-devices)
    * [Part 04 - Cabling the edge switches](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-04---cabling-the-edge-switches)
    * [Part 05 - Configure switches for trunking](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-05---configure-switches-for-trunking)
    * [Part 06 - Cabling the core switches](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-06---cabling-the-core-switches)
    * [Part 07 - Enable Routing](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-07---enable-routing)
    * [Part 08 - Configure East-West Trunk ](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#part-08---configure-east-west-trunk)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-02%E2%80%901-%E2%80%90-Subnet-Design#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/assets/30fb6c60-8e09-4553-bd18-8f28e91b4c3b), I built a small network design for a school in Packet Tracer to get some practice subnetting and using VLANs.

## Objectives
* Building and completing an IP table to fit requirements.
* Setting up VLANs across various switches
* Configuring PCs with IPv4 information
* Using CLI to:
    * Configure interfaces VLANs
    * Enabling routing on a multi-layer switch

## Completing the lab

### Hardware:
* 4x 2960-24TT Switches
* 2x 3560-24PS Switches
* 6x Laptop-PTs
* 8x PC-PTs
* 16x Copper Straight-Through Cables
* 4x Copper Cross-Over Cables

### Part 01 - Completing an IP table

To start this lab we first began by creating an IP table that we will use to complete the rest of this lab. I was given a list of several networks, with the required number of hosts, and an assigned VLAN number.

| VLAN | VLAN_NAME   | Hosts Needed | Network    | Netmask | Router Address  |
|------|-------------|--------------|------------|---------|-----------------|
| 1    | Management  | 250          | 10.1.10.0  | /24     | 10.1.10.1       |
| 100  | FacStaff    | 200          | 10.1.11.0  | /24     | 10.1.11.1       |
| 110  | Student     | 450          | 10.1.8.0   | /23     | 10.1.8.1        |
| 130  | StuLab1     | 35           | 10.1.12.0  | /26     | 10.1.12.1       |
| 140  | StuLab2     | 35           | 10.1.12.64 | /26     | 10.1.12.65      |
| 200  | StuWireless | 900          | 10.1.0.0   | /22     | 10.1.0.1        |
| 210  | FSWireless  | 650          | 10.1.4.0   | /22     | 10.1.4.1        |

### Part 02 - Packet Tracer Edge Switches Configuration

With my IP table finished, I moved on to working with Packet Tracer. I started by downloading a [template file](https://github.com/user-attachments/files/16840899/NET-330-Module2-Subnet_starter-file-19.zip), which looked as follows:

![image](https://github.com/user-attachments/assets/5c0e88c9-5556-42b8-858c-cb9ba1ca831d)

I began by configuring each of my edge switches. Here I double-clicked the switch in the working space and went to CLI. Here I used the following commands to create the appropriate VLANs:

```
# Elevate terminal
enable 

# Enter the configuration terminal
configure terminal

# Create a VLAN with the database value of 100
vlan 100

# Name the VLAN to 'FacStaff'
name FacStaff

# Create a VLAN with the database value of 110
vlan 110

# Name the VLAN to 'Student'
name Student

# East-02 switch ONLY - Create a VLAN with a database value of 130
vlan 130

# East-02 switch ONLY - Name the VLAN to 'Lab1'
name Lab1

# West-02 switch ONLY - Create a VLAN with a database value of 140
vlan 140

# West-02 switch ONLY - Name the VLAN to 'Lab2'
name Lab2
```

From here, I configured my interfaces to use the appropriate VLANs. I did this by running the following commands:

```
# Exit vlan configuration
exit

# Configure the ports 4-12
interface range FastEthernet 0/4-12

# Set each of these interfaces to set the switch port mode to access, and use the VLAN 100 (FacStaff)
switchport access vlan 100

# Exit out of the interface configuration
exit 

# Configure the ports 13-20
interface range FastEthernet 0/13-20

# Set each of these interfaces to set the switch port mode to access, and use the VLAN 110 (Student)
switchport access vlan 110

# Exit out of the interface configuration
exit 

# East-Edge-02 switch ONLY - Configure the ports 21-24
interface range FastEthernet 0/21-24

# East-Edge-02 switch ONLY - Set each of these interfaces to set the switch port mode to access, and use the VLAN 130 (Lab1)
switchport access vlan 130

# West-Edge-02 switch ONLY - Configure the ports 21-24
interface range FastEthernet 0/21-24

# West-Edge-02 switch ONLY - Set each of these interfaces to set the switch port mode to access, and use the VLAN 140 (Lab2)
switchport access vlan 140

# Exit out of the configuration terminal
exit
```

With my edge switches configured, I moved on to configuring each of the end devices.

### Part 03 - Configuring end-user devices

I started by configuring each of my FacStaff PCs. I gave each of these a default gateway of 10.1.11.1, a /24 subnet mask of 255.255.255.0, and a valid IP underneath that network (10.1.11.2-7):

![image](https://github.com/user-attachments/assets/2fc30489-d809-4443-af61-b7df6ad7ded9)

Next, I configured each of the Student PCs. I gave each of these a default gateway of 10.1.8.1, a /23 subnet mask of 255.255.254.0, and a valid IP address underneath that network (10.1.8.2-7):

![image](https://github.com/user-attachments/assets/76f742a1-99b5-46a2-8c49-b204be165178)

Moving on, I configured each of the Lab1 PCs. I gave each of these a default gateway of 10.1.12.1, a /26 subnet mask of 255.255.255.192, and a valid IP address underneath that network (10.1.12.2-3):

![image](https://github.com/user-attachments/assets/54bda9c6-24dc-40e1-9e33-867b2f4910ae)

Finally, I configured the Lab2 PC. I gave it a default gateway of 10.1.12.65, a /26 subnet mask of 255.255.255.192, and a valid IP address underneath that network (10.1.12.66):

![image](https://github.com/user-attachments/assets/7eb6f05d-a08e-410e-b236-9f22f93b3db8)

After configuring my end devices I moved to cabling them to the edge switches.

### Part 04 - Cabling the edge switches

I started by cabling the FacStaff PCs. I selected copper straight-through cables from the connections tab. I then cabled FastEthernet0 on each PC to its respective switch on the correct interface for the VLAN that is configured for that group (FastEthernet0/4-5):

![image](https://github.com/user-attachments/assets/02afd732-4513-44a9-83ea-c6432b15c004)

I continued this to complete cabling the rest of the Student PCs on interfaces FastEthernet0/13-14, and Lab1/Lab2 PCs on interfaces FastEthernet0/21-24:

![image](https://github.com/user-attachments/assets/c4122ca6-6d30-4437-827a-0864ff659ea6)

With each of my PCs cabled, I tested that they had been configured properly. I pinged across on and across VLANs to ensure that each of the VMs on the same VLAN should be able to communicate, but not those on different VLANs:

![image](https://github.com/user-attachments/assets/03128cb3-2e0d-4d6a-9c74-24633255f01f)

With my PCs communicating properly, I moved on to configuring the core switches.

### Part 05 - Configure switches for trunking

To configure each of the core switches, I double-clicked them and went to the CLI tab. Here I ran the following commands:

```
# Elevate the terminal
enable

# Enter the configuration terminal
configure terminal

# Create a VLAN with the database value of 100
vlan 100

# Name the VLAN to 'FacStaff'
name FacStaff

# Create a VLAN with the database value of 110
vlan 110

# Name the VLAN to 'Student'
name Student

# Create a VLAN with a database value of 130
vlan 130

# Name the VLAN to 'Lab1'
name Lab1

# Create a VLAN with a database value of 140
vlan 140

# Name the VLAN to 'Lab2'
name Lab2

# Exit VLAN configuration
exit

# Configure interfaces FastEthernet 0/1-2
interface range FastEthernet 0/1-2

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 130
switchport trunk allowed vlan add 140
```

I then moved on to configuring each of the edge switches' FastEthernet 0/1-2 interfaces to allow for trunking for the newly created VLANs. I did this with the following commands:

```
# Elevate CLI
enable

# Enter the configuration terminal
configuration terminal

# Configure interfaces FastEthernet 0/1-2
interface range FastEthernet 0/1-2

# Set the switchport mode to trunk
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
# East-Edge-02 ONLY
switchport trunk allowed vlan add 130
# West-Edge-02 ONLY
switchport trunk allowed vlan add 140
```

This concludes my switch configuration for now, and I went on to cabling the core switches to the edge switches. 

### Part 06 - Cabling the core switches

To start, I selected the Connections tab on the bottom and selected the cross-over cable. I then cabled FastEthernet 0/1 on each edge switch to FastEthernet 0/1-2 on the core switches.

![image](https://github.com/user-attachments/assets/aa34fea5-5850-45a3-aab2-2cc4b0b0f0d3)


After this, I verified that each PC on a VLAN could ping a PC on the same VLAN on a different switch:

![image](https://github.com/user-attachments/assets/002e9f50-6d42-4250-8fc3-4a596c14b21c)

Next, I went on to enable routing on the multi-layer core switches.

### Part 07 - Enable Routing

To set up routing, I started by going back to the CLI tab on the East-Core-Switch. Here I ran the following commands to enable IP routing, and configure each VLAN with an IP:

```
# Elevate CLI
enable

# Enter the configuration terminal
configuration terminal

# Enable routing
ip routing

# Configure VLAN 100 (FacStaff)
interface vlan 100
ip address 10.1.11.1 255.255.255.0 

# Configure VLAN 110 (Student)
interface vlan 110
ip address 10.1.8.1 255.255.254.0 

# Configure VLAN 130 (Lab1)
interface vlan 130
ip address 10.1.12.1 255.255.255.192

# Configure VLAN 140 (Lab2)
interface vlan 140
ip address 10.1.12.65 255.255.255.192
```
With this all finished, I went on to configure the East and West core switches for trunk access between each other.

### Part 08 - Configure East-West Trunk

To configure each core switch so that they can communicate with each other, I started by going to the CLI tab for each. Here I ran the following commands:

```
# Elevate CLI
enable

# Enter the configuration terminal
configuration terminal

# Select the GigabitEthernet 0/1 interface
interface GigabitEthernet 0/1

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 130
switchport trunk allowed vlan add 140
```

Finally, I cabled these core switches together with copper straight-through cables on the GigabitEthernet 0/1 interface. I then pinged across the network to ensure that PCs could ping other PCs on the other end of the network. 

![image](https://github.com/user-attachments/assets/1345aa50-3033-408d-a991-677372b73ecf)

![image](https://github.com/user-attachments/assets/78613a6b-69a8-470f-85ab-a620708571e5)

To wrap everything up, I saved my switch configurations with the following command:

```
# Save the running-config to the startup-config
copy running-config startup-config
```

## Deliverables
My submission can be found [at this link here](https://github.com/user-attachments/files/16853196/Lab.02-1.zip). The packet tracer file was the only deliverable required for this lab.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>