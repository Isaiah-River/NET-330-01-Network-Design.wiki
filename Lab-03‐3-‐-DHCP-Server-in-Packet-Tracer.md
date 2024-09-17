# Navigation
* [Overview]()
* [Objectives]()
* [Completing the lab]()
    * [Hardware]()
    * [Part 01 -]()
    * [Part 02 -]()
    * [Part 03 -]()
* [Deliverables]()
    * [Deliverable 01 - ]()
## Overview
## Objectives
## Completing the lab
### Hardware
### Part 01 - 
### Part 02 - 
### Part 03 -
## Deliverables
### Deliverable 01 - Setting up DHCP

To start, I began by going to my DHCP-01 server. Here I clicked on the services tab and underneath DHCP, I turned DHCP on:

![image](https://github.com/user-attachments/assets/ce0c28f8-3cda-4506-8459-c3a97f43bf47)


Add PC to east core

Get DHCP address

![image](https://github.com/user-attachments/assets/4f187c9a-692a-4ffe-9b19-7ea707c8501c)


East core switch
```
enable
conf t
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

Set PCs to get DHCP addresses
![image](https://github.com/user-attachments/assets/4635152a-bfc0-4ecb-87a3-1425ed18cc8a)



![image](https://github.com/user-attachments/assets/253eed88-1a1d-4fee-b6fa-8b7286f46b95)

