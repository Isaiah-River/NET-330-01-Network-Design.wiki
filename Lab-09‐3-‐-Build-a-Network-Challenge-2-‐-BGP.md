# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#completing-the-lab) 
    * [Part 01 - Additional work on BTV router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#part-01---additional-work-on-btv-router)
    * [Part 02 - Configuring Vermont ISP router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#part-02---configuring-vermont-isp-router)
    * [Part 03 - Configuring Pacific ISP router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#part-03---configuring-pacific-isp-router)
    * [Part 04 - Configuring Partner Co router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#part-04---configuring-partner-co-router)
    * [Part 05 - Configuring Customer Co router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#part-05---configuring-customer-co-router)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-09%E2%80%903-%E2%80%90-Build-a-Network-Challenge-2-%E2%80%90-BGP#deliverables)
    * Deliverable 01 - 

## Overview
In this [lab](https://github.com/user-attachments/assets/ab7503cb-df2c-4ed7-9a3f-d20a9f0def0c), we worked on an extension from Challenge 1.  The goal was to use BGP to extend network connectivity to a Partner Network and a Customer Network.

## Objectives
* Configure default route
* Configure OSPF on the Foster 202 Co
* Configure BGP routing for ISPs, Partner, Customer, and external Foster 202

## Completing the lab 
### Part 01 - Additional work on BTV router

To start this lab, I had to do some additional configuration on the BTV router, setting OSPF to send its default route to other routes in the area. I did this by running the following commands:

```
enable
conf t

# Configure interface to the Vermont ISP router
interface FastEthernet0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
exit

# Configure the default routing 
ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1

network 192.168.2.0 0.0.0.3 area 1

# Send default route to other routers in the area
default-information originate

redistribute ospf 1

exit

# Advertise all of the Foster 202 Co routes
router bgp 1010
redistribute ospf 1
```

### Part 02 - Configuring Vermont ISP router

After finishing up the configuration for the BTV router, I had to configure the ISP router, setting its interface's IPs and the BGP configuration. I did this by running the following commands on the Vermont ISP router:

```
enable
conf t
hostname Vermont-ISP

interface FastEthernet0/0
ip address 192.168.1.1 255.255.255.252
no shutdown

interface FastEthernet0/1
ip address 192.168.2.1 255.255.255.252
no shutdown

exit
router bgp 1010
neighbor 192.168.1.1 remote-as 2054
network 10.10.52.0 mask 255.255.255.0
```

### Part 03 - Configuring Pacific ISP router

I then moved on to configuring the Pacific ISP router, I did this by running the following commands:

```
enable
conf t
hostname Pacific-ISP

router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.1.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
network 192.168.3.0 mask 255.255.255.252


interface FastEthernet0/0
ip address 192.168.1.2 255.255.255.252
no shutdown

interface FastEthernet0/1
ip address 192.168.3.1 255.255.255.252
no shutdown

interface Serial0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
```
### Part 04 - Configuring Partner Co router
Partner Co
```
enable
conf t
hostname Partner-Co

router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 192.168.3.0 mask 255.255.255.252
network 10.16.6.0 mask 255.255.255.0



interface FastEthernet0/0
ip address 192.168.3.2 255.255.255.252
no shutdown

interface FastEthernet0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
```
### Part 05 - Configuring Customer Co router

Customer Co
```
enable
conf t
hostname Customer-Co
interface Serial0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown

interface FastEthernet0/0
ip address 10.200.24.1 255.255.255.0
no shutdown

router bgp 5132 
neighbor 192.168.4.1 remote-as 2054
network 192.168.4.0 mask 255.255.255.252
network 10.200.24.0 mask 255.255.255.0
```

## Deliverables
#### Deliverable 01 - Screenshot of "sh ip route" on Pacific ISP
> This screenshot shows me running the "sh ip route" on the Pacific ISP router after configuring each of my networks.
>
> ![image](https://github.com/user-attachments/assets/58425437-ddf2-46dc-8e50-afd9c829af15)

#### Deliverable 02 - Screenshot of "sh ip route" on Vermont ISP
> This screenshot shows me running the "sh ip route" on the Vermont ISP router after configuring each of my networks.
>
> ![image](https://github.com/user-attachments/assets/e94314b4-4d1e-4d7c-b96a-713ec6e51ad4)

#### Deliverable 03 - Screenshot of "sh ip route" on BTV-Router
> This screenshot shows me running the "sh ip route" on the BTV router after configuring each of my networks.
>
> ![image](https://github.com/user-attachments/assets/bf1f40c0-f5e6-4378-b023-c107dd73a3d7)

#### Deliverable 04 - Screenshot of Customer PC pinging Data-Center Station
> This screenshot shows a successful ping from the Customer PC to the Data-Center Station.
>
> ![image](https://github.com/user-attachments/assets/f9c17fda-c169-4127-9411-405aaafc4c19)
