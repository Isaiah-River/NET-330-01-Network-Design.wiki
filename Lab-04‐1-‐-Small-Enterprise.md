# Navigation
## Overview
* [Overview]()
* [Objectives]()
* [Completing the lab]()
    * [Hardware]()
    * [Part 01 -]()
    * [Part 02 -]()
    * [Part 03 -]()
    * [Part 04 -]()
    * [Part 05 -]()
* [Deliverables]()
    * [Deliverable 01 -]()
## Objectives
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
### Part 02 - Configuring Central-MLS
### Part 03 - Resetting North-Central-Switches password
### Part 04 - Configuring North-Central-Switch and South-Central-Switch
### Part 05 - Configuring Central-Clinic-PC and Central-Admin-PC




```

enable
conf t
hostname Central-MLS
ip routing
vlan 200
name Central-Clinic
ip address 192.168.20.1 255.255.255.0
vlan 210
name Central-Admin
ip address 192.168.20.1 255.255.255.0
exit
int GigabitEthernet2/0/1
switchport trunk encapsulation dot1q
switchport trunk allowed vlan 200
switchport trunk allowed vlan 210
int GigabitEthernet2/0/2
switchport trunk encapsulation dot1q
switchport trunk allowed vlan 200
switchport trunk allowed vlan 210
```

## Deliverables
### Deliverable 01 - 