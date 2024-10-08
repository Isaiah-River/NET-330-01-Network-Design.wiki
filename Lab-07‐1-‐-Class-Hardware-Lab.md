# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#hardware)
    * [Part 01 - Setting up our hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#part-01---setting-up-our-hardware)
    * [Part 02 - Configure distribution switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#part-02---configure-distribution-switch)
    * [Part 03 - Configuring the edge switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#part-03--configuring-the-edge-switch)
    * [Part 04 - Configuring end devices](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#part-04---configuring-end-devices)
* [Deliverables ](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#deliverable)
    * [Deliverable 01 - Screenshot of the multilayer switch config](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#deliverable-01---screenshot-of-the-multilayer-switch-config)
    * [Deliverable 02 - Screenshot of successful access of 153.104.5.10 webpage from Admin PC](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#deliverable-02---screenshot-of-successful-access-of-153104510-webpage-from-admin-pc)
    * [Deliverable 03 - Screenshot of successful access of 153.104.5.10 webpage from Staff PC](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-07%E2%80%901-%E2%80%90-Class-Hardware-Lab#deliverable-03---screenshot-of-successful-access-of-153104510-webpage-from-staff-pc)
## Overview
In this [lab](https://github.com/user-attachments/assets/d5b87cf9-d6f7-42ef-9cd7-b331fd1a1daf), we worked in groups to set up an edge and distribution switch with the goal of having two PCs on different VLANs connect to a web server.

## Objectives
* Configuring edge and distribution switches
* Setting up a gateway of last resort
* Configuring VLANs

## Completing the lab
### Hardware 
* 2x [1841 Router](https://github-production-user-asset-6210df.s3.amazonaws.com/122812369/366048537-850580ee-bab5-472d-86a2-fb2aca076c5f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20241008%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20241008T164732Z&X-Amz-Expires=300&X-Amz-Signature=f48cf90805e717d787a3858fbc24a789f5393cd161ef921cb12ec0d4dc73fef7&X-Amz-SignedHeaders=host)
* 4x [Copper straight-through cables](https://github-production-user-asset-6210df.s3.amazonaws.com/122812369/366048278-d0a0eb91-9e1d-4b01-8b7e-69ca8cc11829.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20241008%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20241008T164713Z&X-Amz-Expires=300&X-Amz-Signature=f32aee8da0bcf7f1f68f01c7c9f52e6083355063dbf2e5bd850e68b4b71c0d11&X-Amz-SignedHeaders=host)
* 2x Workstations Booted Into [Kali Linux Thumbdrives](https://www.kali.org/docs/usb/live-usb-install-with-windows/)
* 1x [Cisco Console Cable](https://github.com/user-attachments/assets/17f5c967-f745-4812-9c38-bf709473b40c)
### Part 01 - Setting up our hardware
To start this lab off we had to set up our hardware from the distribution layer down.

![image](https://github.com/user-attachments/assets/5c24691d-2079-4bdb-a019-e3d50cbc087f)

After everything was hooked up we could move on to configuring our switches.

### Part 02 - Configure distribution switch
We first configured our distribution switch by using PuTTY to connect through the console cable and running the following commands:
```
# Erase the current configuration and restart the switch
enable
write erase
do reload

# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
conf t
hostname G3-DR

# Enable routing
ip routing

# Create the two VLANS for our group (VLAN 300 & 310)
vlan 300
name G3-Admin
vlan 310
name G3-Staff
exit

# Configure the VLAN addresses
int vlan 300
ip address 172.16.30.1 255.255.255.0
no shutdown
int vlan 310
ip address 172.16.31.1 255.255.255.0
no shutdown
exit 

# Configure the interface connected to our edge switch
int GigabitEthernet 2/0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 310


# Set our gateway of last resort pointing to the web server
ip route 0.0.0.0 0.0.0.0 153.104.1.1

# Set the address for our default VLAN
int vlan 1
ip address 153.104.1.30 255.255.255.0
```

After setting up our MLS, we ran the `do show run` command to view our configuration and took a screenshot for our first deliverable.

![image](https://github.com/user-attachments/assets/fd099009-44c5-4fba-ac71-053a06aa6550)

![image](https://github.com/user-attachments/assets/3f647e4f-2d30-45bc-852e-f4962770e846)


### Part 03- Configuring the edge switch

With our distribution switch set up, we could move on to setting up our edge switch. We did this by once again connecting through PuTTY and running the following commands:

```
# Erase the current configuration and restart the switch
enable 
write erase
do reload

# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
conf t
hostname G3-Edge

# Add our VLANs
vlan 300
name G3-Admin
vlan 310
name G3-Staff
exit

# Configure the interface connected to our distribution switch
int GigabitEthernet 2/0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 310

# Configure the interface connected to our Admin PC
int GigabitEthernet 2/0/2
switchport mode access
switchport access vlan 300

# Configure the interface connected to our Staff PC
int GigabitEthernet 2/0/3
switchport mode access
switchport access vlan 310
```

### Part 04 - Configuring end devices
With both of our switches set up, we booted into Kali using thumb drives on two computers. Here we set the IP of the one hooked up to the GigabitEthernet2/0/2 to 172.16.30.2 (Admin), and the one hooked up to the GigabitEthernet2/0/2 to 172.16.31.2 (Staff).

![image](https://github.com/user-attachments/assets/c03fff02-0c28-40bd-9bb3-14f87bb4fa83)

With everything configured, we were ready to capture our last two deliverables. We did this by accessing the web server from both our Staff and Admin PCs by navigating to the address 153.104.5.10 and taking screenshots of two of our deliverables.

![image](https://github.com/user-attachments/assets/1af784e5-6672-489b-8fa8-e0ab3d1ff641)

![image](https://github.com/user-attachments/assets/c7efb631-3dc9-41a2-8690-e5a1e79b9a0e)

## Deliverable

My submission can be found [at this link here]().

### Deliverable 01 - Screenshot of the multilayer switch config
> This screenshot shows our multilayer switch configuration.
>
> ![image](https://github.com/user-attachments/assets/fd099009-44c5-4fba-ac71-053a06aa6550)
>
> ![image](https://github.com/user-attachments/assets/3f647e4f-2d30-45bc-852e-f4962770e846)

### Deliverable 02 - Screenshot of successful access of 153.104.5.10 webpage from Admin PC
> This screenshot shows the Admin PC successfully pulling up the 153.104.5.10 webpage.
>
> ![image](https://github.com/user-attachments/assets/1af784e5-6672-489b-8fa8-e0ab3d1ff641)

### Deliverable 03 - Screenshot of successful access of 153.104.5.10 webpage from Staff PC
> This screenshot shows the Staff PC successfully pulling up the 153.104.5.10 webpage.
>
> ![image](https://github.com/user-attachments/assets/c7efb631-3dc9-41a2-8690-e5a1e79b9a0e)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>