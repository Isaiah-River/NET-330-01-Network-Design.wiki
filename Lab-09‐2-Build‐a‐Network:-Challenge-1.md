# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#hardware)
    * [Part 01 - Configuring BTV-Dist-Multi-LayerSwitch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#part-01---configuring-btv-dist-multi-layerswitch)
    * [Part 02 - Configuring the BTV Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#part-02---configuring-the-btv-router)
    * [Part 03 - Configuring the MTL Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#part-03---configuring-the-mtl-router)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#deliverables)
    * [Deliverable 01 - Screenshot of "sh ip route" on BTV-Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#deliverable-01---screenshot-of-sh-ip-route-on-btv-router)
    * [Deliverable 02 - Screenshot of "sh ip route" on MTL-Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#deliverable-02---screenshot-of-sh-ip-route-on-mtl-router)
    * [Deliverable 03 - Screenshot of User Laptop pinging Montreal Laptop](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%901-Build%E2%80%90a%E2%80%90Network:-Challenge-1#deliverable-03---screenshot-of-user-laptop-pinging-montreal-laptop)

## Overview
In this [lab](https://github.com/user-attachments/assets/43951ad9-ffae-42bb-ba7d-ba3455b590dd), we worked together as a class to build a more complicated network using hardware to familiarize ourselves with BGP. This first part involved setting up a simple network using OSPF between a Burlington network and a Montreal network. 
## Objectives
* Configure Burlington and Montreal networks using an IP table
* Configure OSPF on the appropriate router/multi-layer switches

## Completing the lab
### Hardware
* 3x Laptop-PTs
* 1x 3550-24PS Multi-Layer Switch
* 2x 1841 Routers
* 1x 2950T-24 Switch
* 5x copper Straight-Through Cables
* 1x Serial Cable

### Part 01 - Configuring BTV-Dist-Multi-LayerSwitch

To start, I configured the multi-layer switch. In order to do this, I ran the following commands:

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

### Part 02 - Configuring the BTV Router

After configuring my multi-layer switch, I went on to configure the BTV router. I did this by running the following commands:

```
enable
conf t
hostname BTV-Router

# Set interface to BTV-Mulit-Layer-Switch
interface FastEthernet 0/0
no shutdown
ip address 172.16.10.1 255.255.255.0 

# Set interface to MTL-Router
interface Serial0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown

exit
# Set up OSPF with the instance number of 1
router ospf 1
# Add both directly connected networks underneath area 1
network 172.16.0.0 0.0.0.3 area 1
network 172.16.10.0 0.0.0.255 area 1
```

### Part 03 - Configuring the MTL Router
I then moved on and configured the last router. I did this by running the following commands:
```
enable
conf t
hostname MTL-Router

# Set interface to BTV router
interface Serial0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown

# Set interface to the MTL switch
interface FastEthernet0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit

# Set up ospf with instance of 1
router ospf 1
# Set the directly connected networks underneath area 1
network 172.16.0.0 0.0.0.3 area 1
network 172.16.20.0 0.0.0.255 area 1
```

At this point, I checked connectivity. After confirming that the networks had connectivity and were able to ping each other, I was ready to capture my deliverables.

## Deliverables 
My submission can be found [at this link here](https://github.com/user-attachments/files/17633293/Class.Lab.09-1.Build.a.Network.Challenge.1.docx).

### Deliverable 01 - Screenshot of "sh ip route" on BTV-Router
> This screenshot shows the `sh ip route` command ran on the BTV-Router to show its IP routing table.
>
>![image](https://github.com/user-attachments/assets/f21e60dd-5be7-40a9-a7d4-474aec02c6aa)

### Deliverable 02 - Screenshot of "sh ip route" on MTL-Router
> This screenshot shows the `sh ip route` command ran on the MTL-Router to show its IP routing table.
> 
> ![image](https://github.com/user-attachments/assets/dec21b69-545c-4b33-a77b-8de0eb27a839)

### Deliverable 03 - Screenshot of User Laptop pinging Montreal Laptop
> This screenshot shows a successful ping from the User Laptop to the Montreal Laptop.
> 
> ![image](https://github.com/user-attachments/assets/5d485a18-5836-4283-9b33-08595cedb901)
