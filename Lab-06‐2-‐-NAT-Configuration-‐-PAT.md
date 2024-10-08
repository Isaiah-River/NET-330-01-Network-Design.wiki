# Navigation
## Overview
## Objectives
## Completing the lab
### Hardware
### Part 01 - Configure Router 1
```
# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
configure terminal
hostname R1

# Configure the two interfaces
interface fastethernet 0/0
ip address 192.168.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
```

### Part 02 - Configure Router 2

```
# Elevate the terminal, enter the configuration terminal, and set the hostname
enable
configure terminal
hostname R0

# Configure the two interfaces
interface fastethernet 0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.2 255.0.0.0
no shutdown
exit
```

### Part 03 - Configure routing

On Router 1:
```
# Configure the default routing
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

### Part 04 - Configure PAT on Router 1

On router 1:
```
# Set the inside interface
interface fastEthernet 0/0
ip nat inside
exit

# Set the outside interface
interface serial 0/0/0
ip nat outside
exit

# Create a static rule
ip nat inside source static 10.0.0.2 50.0.0.1

ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
access-list 1 permit 192.168.0.0 0.0.0.255
ip nat inside source list 1 pool test overload
```

After this, I opened up the web browser on PC0 and connected to the web server on 20.0.0.2:

![image](https://github.com/user-attachments/assets/10edbb9a-91a0-4dda-85c4-f7f8afd7eb50)

I then ran the following command to view NAT translations:

```
show ip nat translations
```

![image](https://github.com/user-attachments/assets/4fa78d77-985b-4bc6-aa9c-d6eed4d61011)


### Deliverables 