# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#hardware)
    * [Part 01 - Filling out an IP table](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#part-01---filling-out-an-ip-table)
    * [Part 02 - Configuring Routers](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#part-02---configuring-routers)
    * [Part 03 - Configuring end devices](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#part-03---configuring-end-devices)
    * [Part 04 - Configure OSPF on routers](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#part-04---configure-ospf-on-routers)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#deliverables)
    * [Deliverable 01 - Submit a screenshot of a successful ping from East to West PC](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#deliverable-01---submit-a-screenshot-of-a-successful-ping-from-east-to-west-pc)
    * [Deliverable 02 - Output of "sh ip route" on Data Center Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#deliverable-02---output-of-sh-ip-route-on-data-center-router)
    * [Deliverable 03 - Output of "sh ip route" on East Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#deliverable-03---output-of-sh-ip-route-on-east-router)
    * [Deliverable 04 - Output of "sh ip route" on West Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-08B-%E2%80%90-OSPF-PT-Activity#deliverable-04---output-of-sh-ip-route-on-west-router)

## Overview
In this [lab](https://github.com/user-attachments/assets/82586987-fb1b-4c15-adb3-2e9b08eee2e8), I worked in Packet Tracer to configure OSPF for a small enterprise with 4 routers.

## Objectives
* Configure routers and end points using an IP table
* Configuring OSPF on routers

## Completing the Lab
### Hardware
* 2x PC-PTs
* 2x 2960-24TT switches
* 4x 2911 routers
* 4x Copper straight-through cables
* 3x Copper cross-over cables

### Part 01 - Filling out an IP table
To start this lab I began by filling out the provided IP table template. 

| Network Name                       | Network Address | Subnet Mask     | Default Gateway | Router Acting as Gateway |
|------------------------------------|-----------------|-----------------|-----------------|--------------------------|
| Border-to-DataCenter-Router3       | 10.1.10.0       | 255.255.255.248 | 10.1.10.1       | Border-Router1           |
| East-Router2-to-DataCenter-Router3 | 10.1.1.20       | 255.255.255.252 | 10.1.1.21       | East-Router2             |
| DataCenter-to-West-Router4         | 10.1.1.32       | 255.255.255.252 | 10.1.1.33       | DataCenterRouter3        |
| East                               | 10.1.20.0       | 255.255.255.0   | 10.1.20.1       | East-Router2             |
| West                               | 10.1.40.0       | 255.255.255.0   | 10.1.40.1       | West-Router4             |

### Part 02 - Configuring Routers
I then moved on to configuring each of my networks. I did this by running the following commands on the corresponding routers, changing both their IP addresses on their interfaces, as well as their hostnames:

Border-Router1:
```
enable
conf t
hostname Isaiah-Border-Router1
interface GigabitEthernet0/0
ip address 10.1.1.1 255.255.255.248
no shutdown
exit
exit
copy run start 
```

DataCenter-Router3:

```
enable
conf t
hostname Isaiah-DataCenter-Router3
interface GigabitEthernet0/0
ip address 10.1.1.22 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.1.33 255.255.255.252
no shutdown
interface GigabitEthernet0/2
ip address 10.1.1.2 255.255.255.248
no shutdown
exit
exit 
copy run start
```

East-Router2:
```
enable
conf t
hostname Isaiah-East-Router2
interface GigabitEthernet0/0
ip address 10.1.1.21 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.20.1 255.255.255.0
no shutdown
exit
exit
copy run start
```
West-Router4:
```
enable
conf t
hostname Isaiah-west-Router4
interface GigabitEthernet0/0
ip address 10.1.1.34 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.40.1 255.255.255.0
no shutdown
exit
exit
copy run start
```

This concluded my basic configuration for the routers.

### Part 03 - Configuring end devices

With my routers configured, I moved on and configured the end devices. I started by giving East-PC an IP address of `10.1.20.2`, a subnet mask of `255.255.255.0` and a default gateway of `10.1.20.1`. 

![image](https://github.com/user-attachments/assets/c081164f-b979-4f46-8324-7c056b40cc13)

I then gave West-PC an IP address of `10.1.40.2`, a subnet mask of `255.255.255.0` and a default gateway of `10.1.40.1`.

![image](https://github.com/user-attachments/assets/04d35758-8fcb-4760-bfac-796056af0662)


### Part 04 - Configure OSPF on routers

At this point I was ready to configure OSPF on my routers. I did this by running the following commands on the corresponding routers: 

Border-Router1:
```
enable
conf t
# Create an OSPF instance with an ID of 1
router ospf 1
# Advertise all the directly connected networks
network 10.1.1.0 0.0.0.7 area 0
exit
exit
copy run start
```

DataCenter-Router3
```
enable
conf t
# Create an OSPF instance with an ID of 1
router ospf 1
# Advertise all the directly connected networks
network 10.1.1.0 0.0.0.7 area 0
network 10.1.1.20 0.0.0.3 area 0
network 10.1.1.32 0.0.0.3 area 0
exit
exit
copy run start

```

East-Router2
```
enable
conf t
# Create an OSPF instance with an ID of 1
router ospf 1
# Advertise all the directly connected networks
network 10.1.1.20 0.0.0.3 area 0
network 10.1.20.0 0.0.0.255 area 0
exit
exit
copy run start
```

West-Router4
```
enable
conf t
# Create an OSPF instance with an ID of 1
router ospf 1
# Advertise all the directly connected networks
network 10.1.1.32 0.0.0.3 area 0
network 10.1.40.0 0.0.0.255 area 0
exit
exit
copy run start
```

### Deliverables
My submission can be found [at this link here](https://docs.google.com/document/d/1ecRrBs2XqDp604La03nYQY0gzBTRzd1Fi660X-jEzqM/edit?usp=sharing). My packet tracer file can be found at this link here.

#### Deliverable 01 - Submit a screenshot of a successful ping from East to West PC
> This screenshot shows a successful ping from the East PC to the West PC after setting up my devices and configuring OSPF.
> 
> ![image](https://github.com/user-attachments/assets/3a02e4ca-ca4f-4bee-8477-041ec1ca4389)
#### Deliverable 02 - Output of "sh ip route" on Data Center Router 
> This screenshot shows me running the “sh ip route” command on DataCenter-Router3 to display the routing table for all the configured networks. 
> 
> ![image](https://github.com/user-attachments/assets/f9ad5184-ba92-4eaf-9871-3e0ed484c4a5)

#### Deliverable 03 - Output of "sh ip route" on East Router
> This screenshot shows me running the “sh ip route” command on East-Router2 to display the routing table for the configured networks.
> 
> ![image](https://github.com/user-attachments/assets/a1bce1e1-f0e1-4817-925f-ce864a66227d)

#### Deliverable 04 - Output of "sh ip route" on West Router
> This screenshot shows me running the “sh ip route” command on West-Router4 to display the routing table for the configured networks.
> 
> ![image](https://github.com/user-attachments/assets/01f10f2f-d863-4665-81bb-096826c78e10)


