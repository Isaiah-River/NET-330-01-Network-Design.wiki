# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#hardware)
    * [Part 01 - Setting up our hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#part-01---setting-up-our-hardware)
    * [Part 02 - Configuring Central-MLS](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#part-02---configuring-central-mls)
    * [Part 03 - Resetting the password on the North-Central-Switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#part-03---resetting-the-password-on-the-north-central-switch)
    * [Part 04 - Configuring North-Central-Switch and South-Central-Switch](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#part-04---configuring-north-central-switch-and-south-central-switch)
    * [Part 05 - Configuring Central-Clinic-PC and Central-Admin-PC](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#part-05---configuring-central-clinic-pc-and-central-admin-pc)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#deliverables)
    * [Deliverable 01 -  A screenshot showing that Central-Admin-PC can ping Central-Clinic-PC](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#deliverable-01---a-screenshot-showing-that-central-admin-pc-can-ping-central-clinic-pc)
    * [Deliverable 02 - Notes](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-04%E2%80%901-%E2%80%90-Small-Enterprise#deliverable-02---notes)

## Overview
In this [lab](https://github.com/user-attachments/assets/c5325796-5c52-496e-b30a-df3d8fc6471b), we got some more hands-on experience in building a network that would serve as a mock distribution area.

## Objectives
* Configuring switches:
    * Creating VLANs
    * Assigning port access types
    * Assigning VLANs to ports
* Resetting the configuration on a switch
* Resetting a password on a switch

## Completing the lab
### Hardware
* 3x Cisco Switches (3750’s)
* 3x Power Cables
* 1x Console Cable
* 4x Ethernet Cables
* 3x Workstations:
    * 1 to Console into switches and have Canvas/Lab materials
    * 2 to boot to Kali with USB tokens - they will be your Clinic and Admin PC

### Part 01 - Setting up our hardware
To start this lab, our group started by wiring up our switches, leaving out the ethernet cables for the time being. After hooking up our power cables and console cables, we turned our switches on and [remotely connected](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-02---connecting-to-our-routers-console) to the server that would serve as our Central multi-layer switch via PuTTY.

### Part 02 - Configuring Central-MLS

We took note of the IP allocation for our VLANs:

| VLAN Name      | VLAN # | Net/Mask        | Default Gateway |
|----------------|--------|-----------------|-----------------|
| Central Clinic | 200    | 192.168.20.0/24 | 192.168.20.1    |
| Central Admin  | 210    | 192.168.21.0/24 | 192.168.21.1    |

After connecting to our Central-MLS switch, we started by resetting the settings on the switch. We did this by running the following commands:

```
# Erase the current configuration
write erase

# Reboot the switch
reboot
```
This reset the configuration for the switch, it's important to note that this does not clean up the VLAN database. We then started to configure our switch by running the following commands:

```
# Elevate the terminal
enable

# Enter the configuration terminal
configuration terminal

# Enable routing
ip routing

# Set the hostname of the switch
hostname Central-MLS

# Configure VLAN 200
vlan 200
name Central-Clinic
ip address 192.168.20.1 255.255.255.0

# Configure VLAN 210
vlan 210
name Central-Admin
ip address 192.168.21.1 255.255.255.0

# Exit out of the VLAN configuration
exit

# Configuring the GigabitEthernet2/0/1 interface
int GigabitEthernet2/0/1
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 210

# Configuring the GigabitEthernet2/0/2 interface
int GigabitEthernet2/0/2
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 210

# Exit out of the configuration terminal and save the running configuration to the startup configuration 
exit
exit
copy run start
```

With the Central-MLS configured, I moved on to configuring the North-Central-Switch and the South-Central-Switch.

### Part 03 - Resetting the password on the North-Central-Switch

Before I could configure these switches, we ran into an issue that North-Central-Switch had a password set on the switch. To remedy this we had to factory reset the switch. We did this by first unplugging the switch. After this, we held down the mode button and plugged the switch button back in, waiting for 15 seconds. After this, we saw the following text:

```
The system has been interrupted prior to initializing the
flash filesystem.  The following commands will initialize
the flash filesystem, and finish loading the operating
system software:
flash_init
load_helper
boot
switch:
```

This put the switch in recovery mode. From here we initialized the flash file system and deleted the configuration with the following commands:

```
# Initalize the flash file system
flash_init

# View the contents of flash
dir flash:

# Delete the configuration and VLAN information
del flash:config.text
del flash:vlan.dat

# Boot the switch
boot
```

After a lengthy restart, our switch was reset, and we moved on to configuring it.

### Part 04 - Configuring North-Central-Switch and South-Central-Switch

To configure each of the switches I ran the following commands:

```
# Elevate the terminal
enable

# Enter the configuration terminal
configuration terminal

# Change the hostname 
# North-Central-Switch ONLY:
hostname North-Central-Switch
# South-Central-Switch ONLY:
hostname South-Central-Switch

# Configure VLAN 200
vlan 200
name Central-Clinic
ip address 192.168.20.1 255.255.255.0

# Configure VLAN 210
vlan 210
name Central-Admin
ip address 192.168.21.1 255.255.255.0

# Exit out of the VLAN configuration
exit

# Select the GigabitEthernet2/0/2 interface 
int GigabitEthernet2/0/2

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# North-Central-Switch ONLY: Set trunk access for the newly created VLAN 200 (Central Clinic)
switchport trunk allowed vlan add 200

# South-Central-Switch ONLY: Set trunk access for the newly created VLAN 210 (Central Admin)
switchport trunk allowed vlan add 210

# Exit out of the configuration terminal and save the running configuration to the startup configuration 
exit
exit
copy run start
```

This finished up the configuration for these two switches, we then plugged ethernet cables into the appropriate ports. We moved to configuring our two PCs.

### Part 05 - Configuring Central-Clinic-PC and Central-Admin-PC

In order to configure our PCs we first [booted into Kali Linux](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-04---configuring-kali--testing-our-setup) off of the thumb drives. We then edited our network settings, giving each PC appropriate IP addresses (192.168.20.2 and 192.168.21.2). We then restarted networking by opening console and ran the following commands:
```
# Restart networking
sudo systemctl restart networking

# Central-Admin-PC ONLY: Set the hostname
sudo hostname Central-Admin-PC

# Central-Admin-PC ONLY: Ping Central-Clinic-PC
ping 192.168.20.2

# Central-Clinic-PC ONLY: Set the hostname
sudo hostname Central-Clinic-PC

# Central-Clinic-PC ONLY: Ping Central-Admin-PC
ping 192.168.21.2
```

We then took photos of these successful pings for our deliverable.

![image](https://github.com/user-attachments/assets/68954850-0f40-4fbd-a8bb-f2380f003fb1)

![image](https://github.com/user-attachments/assets/129c8175-341a-4a41-949e-8fe2706fb133)


## Deliverables

My submission can be found [at this link here](https://github.com/user-attachments/files/17079117/Lab.4-1.-.Small.Enterprise.-.Isaiah.River.pdf).

### Deliverable 01 - A screenshot showing that Central-Admin-PC can ping Central-Clinic-PC.

> The screenshots below showcase a successful ping from Central-Admin-PC to the Central-Clinic-PC:
>
> ![image](https://github.com/user-attachments/assets/68954850-0f40-4fbd-a8bb-f2380f003fb1)
>
> ![image](https://github.com/user-attachments/assets/129c8175-341a-4a41-949e-8fe2706fb133)

### Deliverable 02 - Notes

> For my final deliverable I had to submit my notes for this lab. This tech journal entry serves as those notes.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>