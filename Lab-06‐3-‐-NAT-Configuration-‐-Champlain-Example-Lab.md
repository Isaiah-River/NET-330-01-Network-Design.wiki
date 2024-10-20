# Navigation
## Overview
## Objectives
## Completing the lab
### Hardware
### Part 01 - Configuring the end devices
To start this lab I had to configure each end device with an IP address, subnet mask, and default gateway. I did this by making use of the provided subnet info:

![image](https://github.com/user-attachments/assets/c4f5b2d1-fc3d-4ee0-8f53-da2692ed9634)

### Part 02 - Setting up PAT on CC Border Router
```

# Permit the Foster network (192.168.3.0/24)
access-list 1 permit 192.168.3.0 0.0.0.255

# Permit the Skiff network (192.168.1.0/24)
access-list 1 permit 192.168.1.0 0.0.0.255

# Define FastEthernet0/0 (192.168.100.1) as the inside interface
interface FastEthernet0/0
ip nat inside

# Define FastEthernet0/1 (219.93.144.1) as the outside interface
interface FastEthernet0/1
ip nat outside

# Configure NAT overload (PAT) using the public IP on FastEthernet0/1
ip nat inside source list 1 interface FastEthernet0/1 overload
```
### Part 03 - Configuring Static NAT 
```
# Static NAT mapping: Map private IP 192.168.7.2 to public IP 219.93.144.2
ip nat inside source static 192.168.7.2 219.93.144.2
```
### Deliverables 

```
enable 
conf t

ip route 0.0.0.0 0.0.0.0 219.93.144.0

interface FastEthernet0/0
ip nat inside
exit

interface FastEthernet0/1
ip nat outside
exit 

ip nat inside source static 192.168.100.2 219.93.144.1
```



<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>