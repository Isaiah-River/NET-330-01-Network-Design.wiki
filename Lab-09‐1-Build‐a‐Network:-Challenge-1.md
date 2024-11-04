# Navigation
## Overview
In this lab, we worked together as a class to build a more complicated network using hardware to familiarize ourselves with BGP.
## Objectives
## Completing the lab
### Hardware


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


BTV Router
```
enable
conf t
hostname BTV-Router
interface FastEthernet 0/0
no shutdown
ip address 172.16.10.1 255.255.255.0 
interface Serial0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
exit
router ospf 1
network 172.16.0.0 0.0.0.3 area 1
network 172.16.10.0 0.0.0.255 area 1


```

MTL Router
```
enable
conf t
hostname MTL-Router
interface Serial0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
interface FastEthernet0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit
router ospf 1
network 172.16.0.0 0.0.0.3 area 1
network 172.16.20.0 0.0.0.255 area 1
```


## Deliverables 



### Deliverable 01 - Screenshot of  "sh ip route" on BTV-Router
![image](https://github.com/user-attachments/assets/f21e60dd-5be7-40a9-a7d4-474aec02c6aa)

### Deliverable 02 - Screenshot of "sh ip route" on MTL-Router
![image](https://github.com/user-attachments/assets/dec21b69-545c-4b33-a77b-8de0eb27a839)

### Deliverable 03 - Screenshot of User Laptop pinging Montreal Laptop

![image](https://github.com/user-attachments/assets/5d485a18-5836-4283-9b33-08595cedb901)
