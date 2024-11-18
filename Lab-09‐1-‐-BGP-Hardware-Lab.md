# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#hardware)
    * [Pre-lab Splitting up the workload](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#pre-lab---splitting-up-the-workload)
    * [Part 01 - Configuring BTV-Dist-Multi-LayerSwitch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#part-01---configuring-btv-dist-multi-layerswitch)
    * [Part 02 - Configuring end devices](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#part-02---configuring-end-devices)
    * [Part 03 - Working with the adjacent groups](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#part-03---working-with-the-adjacent-groups)
* [Deliverable](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-%E2%80%90-BGP-Hardware-Lab#deliverable)

## Overview
In this ![image](https://github.com/user-attachments/assets/fdb4b25e-08e4-40fa-a95f-60d27d8d255b), we worked together as a class to build a more complicated network using hardware to familiarize ourselves with BGP. I took on a small segment at the end of the Burlington network by myself.
## Objectives
* Splitting the workload of a more complicated network into different groups
* Setting up multi-layer switches and routers
* Configuring OSPF to directly connected routers
## Completing the lab
### Hardware
This hardware list is limited to my section of the network.
* 2x PCs booted into Kali Linux
* 1x Multi-layer switch
* 3x Copper straight-through cables

### Pre-Lab - Splitting up the workload
To start this lab, the class split up into groups to cover each section of the network. I was one of the last to pick, so most of the groups had already filled up. This left me to take section one, which no one had signed up for.

![image](https://github.com/user-attachments/assets/26589819-bd05-4af0-8d80-cfcbf5376672)

This was an easy section to configure, so I had no problem working alone. 

### Part 01 - Configuring BTV-Dist-Multi-LayerSwitch

To start my section, I grabbed my hardware, hooked it up, and moved on to configuring the multi-layer switch. In order to do this I ran the following commands:

```
enable
conf t 
hostname BTV-Dist-MultiLayerSwitch

# Enable routing
ip routing

# Create the BTVUser VLAN
vlan 5
name BTVUser

exit 

# Create the BTVDataCenter VLAN
vlan 6 
name BTVDataCenter

exit

# Create the GW VLAN
vlan 10
name GW

# Set the IP for the BTVUser VLAN
int vlan 5
ip address 172.16.5.1 255.255.255.0

# Set the IP for the BTVDataCenter VLAN
int vlan 6
ip address 172.16.6.1 255.255.255.0

# Set the IP for the GW VLAN
int vlan 10
ip address 172.16.10.2 255.255.255.0

# Set the BTV user network
int GigabitEthernet1/0/2
switchport mode access
switchport access vlan 5
no shutdown

# Set the BTV data center network
int GigabitEthernet1/0/3
switchport mode access
switchport access vlan 6
no shutdown

# Set the GW network
int GigabitEthernet1/0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 5
switchport trunk allowed vlan add 6
switchport trunk allowed vlan add 10
no shutdown

exit

# Configure OSPF for each of the directly connected networks
router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.5.0 0.0.0.255 area 0
```

### Part 02 - Configuring end devices
With my network all setup, I had to configure the two end devices. I did this by first booting into Kali Linux on two PCs. I then went to my network configuration. Here I set the IP of the one connected to the interface GigabitEthernet1/0/2 to 172.16.5.2. I then set the GigabitEthernet1/0/1 to 172.16.6.2. After doing this, I pinged from one PC to the other to confirm that they had connectivity.

### Part 03 - Working with the adjacent groups
After ensuring my setup was up and running properly, I went to the adjacent groups and ensured that they had connectivity with my network. After this, I had nothing else to do, so I went to these groups asking if there was anything I could help with. After finding out they were pretty much set, I was trying to think through why some of our connections would drop at a certain point.

## Deliverable
My submission can be found [at this link here](https://github.com/user-attachments/files/17637105/Class.Lab.09.-.BGP.Hardware.Lab.1.docx).