# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#hardware)
    * [Part 01 - Configuring the end devices](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#part-01---configuring-the-end-devices)
    * [Part 02 - Setting up PAT on CC Border Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#part-02---setting-up-pat-on-cc-border-router)
    * [Part 03 - Configuring Static NAT](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#part-03---configuring-static-nat)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-06%E2%80%903-%E2%80%90-NAT-Configuration-%E2%80%90-Champlain-Example-Lab#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/assets/f15c445b-0521-4ae9-8107-6c69867256ad), we used Champlain and the CNCS labs as an example for implementing NAT within a Packet Tracer environment. 

## Objectives
* Configuring all endpoints using a provided subnet information table.
* Configuring PAT on a border router
* Configuring static NAT on a border router

## Completing the lab
### Hardware
* 4x PC-PTs
* 3x Server PTs
* 3x 2960-24TT switches
* 1x Switch-PT-Empty
* 3x 2911 Routers
* 2x 2811 Routers
* 13x Copper straight-through cables
* 1x Copper cross-over cable

### Part 01 - Configuring the end devices
To start this lab I had to configure each end device with an IP address, subnet mask, and default gateway. I did this by making use of the provided subnet info:

![image](https://github.com/user-attachments/assets/c4f5b2d1-fc3d-4ee0-8f53-da2692ed9634)

After ensuring that all of this was configured, I moved on to setting up port address translation on the CC Border Router so that the Foster and Skiff end devices would be able to communicate with the Burlington Telecom Server.

### Part 02 - Setting up PAT on CC Border Router

To set up PAT on the CC Border Router, I ran the following commands:

```
# Elevate and enter the configuration terminal
enable
configuration terminal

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

With my port address translation set up, I ensured that it was working. I did this by first pinging the Burlington Telecom Server from the Skiff and Foster PCs.

![image](https://github.com/user-attachments/assets/19519e7c-802c-495b-b6e3-3b0c2d179c9d)

I then moved on to setting up a static NAT so that PCs would be able to communicate with the public web server on the Ireland network. 

### Part 03 - Configuring Static NAT 

For this next part, I needed to set up a static NAT to map the private IP of the Ireland Pub Web Server to a public IP. I did this by running the following command:

```
# Static NAT mapping: Map private IP 192.168.7.2 to public IP 219.93.144.2
ip nat inside source static 192.168.7.2 219.93.144.2
```

I then tested this by pinging the public web server from the Foster and Skiff PCs.

![image](https://github.com/user-attachments/assets/a049149b-e2db-402c-88dd-87728880b4e9)

Finally, I ran the following command to view the NAT mappings:

```
# Show NAT translations
show ip nat translations
```

![image](https://github.com/user-attachments/assets/e1124bbb-8db3-49c2-a450-403792e66ebf)

### Deliverables 

My submission can be found [at this link here](https://github.com/user-attachments/files/17452058/Lab.06-3.zip). The packet tracer file was the only deliverable required for this lab.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>