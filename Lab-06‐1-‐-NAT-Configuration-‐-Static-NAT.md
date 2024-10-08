# Navigation
## Overview
## Objectives
## Completing the lab
### Hardware
### Part 01 - Configure interfaces on Router 1
```
enable
configure terminal
hostname R1
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
exit
```
### Part 02 -  Configure Interfaces on Router 0
```
enable
configure terminal
hostname R0
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
exit
```

### Part 03 - Configure Routing
On Router 1:
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```
On Router 0:
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```
### Deliverables 