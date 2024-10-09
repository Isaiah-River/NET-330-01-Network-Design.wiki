# Navigation
## Overview
## Objectives
## Completing the lab
### Hardware
### Part 01 - Configuring the end devices
To start this lab I had to configure each end device with an IP address, subnet mask, and default gateway. I did this by making use of the provided subnet info:

![image](https://github.com/user-attachments/assets/c4f5b2d1-fc3d-4ee0-8f53-da2692ed9634)

### Part 02 - Setting up PAT on CC Border Router

### Part 03 -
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