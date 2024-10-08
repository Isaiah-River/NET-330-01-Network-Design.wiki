# Navigation
## Overview
In this [lab](https://github.com/user-attachments/assets/20bd4201-3ce4-4f9e-a776-d3a0af0209bc), we worked in Packet Tracer to build a small enterprise network representing a single distribution zone, setting up DHCP, DNS, and HTTP services.

## Objectives
* Setting up auto-backups in Packet Tracer 
* Configuring edge, distribution, and core switches
* Setting up an IP helper
* Setting up DNS, DHCP, and HTTP services

## Completing the lab

### Hardware
* 6x 2960-24TT switches
* 1x 3560-24PS multilayer switch
* 2x Server-PTs
* 6x Copper cross-over cables
* 2x Copper straight-through cables

### Part 01 - Lab Prep

To start off this lab, I enabled auto-backups in Packet Tracer. To do this I went underneath options and selected preferences. From the preferences window, I went to the miscellaneous tab. From here I set the Auto File Backup Interval to 1 minute:

![image](https://github.com/user-attachments/assets/3e9b16e8-9c0d-4635-862d-db0b340a670f)

I then saved my lab so that auto backups would initiate. With this done, I went on to set up a subnet table that I would use for the remainder of the lab.

### Part 02 - Subnet Table

I set up a subnet table taking note of VLAN Names, VLAN IDs, network addresses, default gateways, host ranges, and DHCP pool ranges for each of the required VLANs for this lab: 

| VLAN Name      | VLAN ID | Network Address | Net/Mask         | Default Gateway | Host Ranges             | DHCP Pool Ranges        |
|----------------|---------|-----------------|------------------|-----------------|-------------------------|-------------------------|
| Default Subnet | 1       | 10.10.0.0       | 255.255.255.0/24 | 10.10.0.1       | 10.10.0.2 - 10.10.0.254 | 10.10.0.2 - 10.10.0.152 |
| Clinic         | 100     | 10.10.1.0       | 255.255.254.0/23 | 10.10.1.1       | 10.10.1.2 - 10.10.2.254 | 10.10.1.2 - 10.10.0.46  |
| Visitor        | 110     | 10.10.3.0       | 255.255.254.0/23 | 10.10.3.1       | 10.10.3.2 - 10.10.4.254 | 10.10.3.2 - 10.10.3.46  |
| Office         | 120     | 10.10.5.0       | 255.255.254.0/23 | 10.10.5.1       | 10.10.5.2 - 10.10.6.254 | 10.10.5.2 - 10.10.3.46  |
| Counseling     | 130     | 10.10.7.0       | 255.255.255.0/24 | 10.10.7.1       | 10.10.7.2 - 10.10.7.254 | 10.10.7.2 - 10.10.0.152 |

With my subnet table complete I could move to actually working within Packet Tracer to build my network

### Part 03 - Setting up the infrastructure

The goal for our lab is to create a single-distribution area. I started by creating three sections: border, core, and edge. I dropped a 3560-24PS multilayer switch in my border section, and named it `Hospital Router`. I then dropped three 2960-24TT switches naming them `North Core`, `South Core`, and `Data Center Core`. I then attached two Server-PTs to the `Data Center Core`, naming them `DNS Server` and `DHCP Server`. Finally, I used copper-cross-over wires and wired each of the core switches to the `Hospital Router`, and the edge switches to the respective core switches. Then using copper-straight-through, I connected each of the servers to the `Data Center Core`. I took a screenshot of this for my second deliverable.  

![image](https://github.com/user-attachments/assets/5feb77aa-8359-4db7-a95e-b3c0eb74cc76)

### Part 04 - Configuring the `Hospital Router`

```
enable 
configure terminal
hostname Hospital-Router
ip routing 

vlan 100
name Clinic
ip address 10.10.1.1 255.255.254.0

vlan 110
name Visitor
ip address 10.10.3.1 255.255.254.0

vlan 120
name Office
ip address 10.10.5.1 255.255.254.0

vlan 130
name Counseling
ip address 10.10.7.1 255.255.255.0

exit

interface vlan 1
ip address 10.10.0.1 255.255.255.0

interface vlan 100
ip address 10.10.1.1 255.255.254.0

interface vlan 110
ip address 10.10.3.1 255.255.254.0

interface vlan 120
ip address 10.10.5.1 255.255.254.0

interface vlan 130
ip address 10.10.7.1 255.255.255.0

interface range FastEthernet0/1-3
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 130
```

This concluded the configuration for the `Hospital Router`.

### Part 05 - Configuring the `North Core` switch

```
enable
configuration terminal 
hostname North-Core

vlan 100
name Clinic

vlan 110 
name Visitor

vlan 120
name Office

vlan 130
name Counseling

exit 

interface vlan 1
ip address 10.10.0.1 255.255.255.0

interface vlan 100
ip address 10.10.1.1 255.255.254.0

interface vlan 110
ip address 10.10.3.1 255.255.254.0

interface vlan 120
ip address 10.10.5.1 255.255.254.0

interface vlan 130
ip address 10.10.7.1 255.255.255.0

interface range FastEthernet0/1-3
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 130
```

### Part 06 - Configure the `North Wing` edge switch

```
enable
conf t
hostname North-Wing

vlan 100
name Clinic

vlan 110 
name Visitor

vlan 120
name Office

vlan 130
name Counseling

exit 

interface vlan 1
ip address 10.10.0.1 255.255.255.0

interface vlan 100
ip address 10.10.1.1 255.255.254.0

interface vlan 110
ip address 10.10.3.1 255.255.254.0

interface vlan 120
ip address 10.10.5.1 255.255.254.0

interface vlan 130
ip address 10.10.7.1 255.255.255.0

interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 130

# Set Clinic 
interface range FastEthernet0/2-7
switchport mode access 
switchport access vlan 100

# Set Visitor
interface range FastEthernet0/8-11
switchport mode access 
switchport access vlan 110

# Set Office
interface range FastEthernet0/12-17 
switchport mode access 
switchport access vlan 120

copy run start
```

### Part 07 - Configuring the `Data Center Core` switch

```
enable
conf t
hostname Data-Center-Core

int vlan 1
ip address 10.10.0.1 255.255.255.0
no shutdown
```

### Part 08 - Configure `DHCP Server`

To configure the `DHCP Server` I started by going to its IP configuration and giving it an IP address of 10.10.0.2, a /24 subnet of 255.255.255.0, and finally a default gateway of 10.10.0.1.

![image](https://github.com/user-attachments/assets/92569aa2-ca68-4226-bed8-7e30898ed63f)

I then went to the 'Services' tab and selected DHCP. I turned DHCP on and added the corresponding DHCP pools for the client VLANs.

![image](https://github.com/user-attachments/assets/84fa6af3-acc2-4bd4-9628-810a4700413e)

Finally, I went to the CLI on the `Hospital Router` and ran the following commands to set an IP helper address pointing to the `DHCP Server`:

```
enable
conf t
ip helper-address 10.10.0.2
```

### Part 09 - Configure `DNS Server`
 
## Deliverables
#### Deliverable 01 - Submit the subnet table
> Below is the subnet table that I used for the rest of this lab:
>
> | VLAN Name      | VLAN ID | Network Address | Net/Mask         | Default Gateway | Host Ranges             | DHCP Pool Ranges        |
> |----------------|---------|-----------------|------------------|-----------------|-------------------------|-------------------------|
> | Default Subnet | 1       | 10.10.0.0       | 255.255.255.0/24 | 10.10.0.1       | 10.10.0.2 - 10.10.0.254 | 10.10.0.2 - 10.10.0.152 |
> | Clinic         | 100     | 10.10.1.0       | 255.255.254.0/23 | 10.10.1.1       | 10.10.1.2 - 10.10.2.254 | 10.10.1.2 - 10.10.0.46  |
> | Visitor        | 110     | 10.10.3.0       | 255.255.254.0/23 | 10.10.3.1       | 10.10.3.2 - 10.10.4.254 | 10.10.3.2 - 10.10.3.46  |
> | Office         | 120     | 10.10.5.0       | 255.255.254.0/23 | 10.10.5.1       | 10.10.5.2 - 10.10.6.254 | 10.10.5.2 - 10.10.3.46  |
> | Counseling     | 130     | 10.10.7.0       | 255.255.255.0/24 | 10.10.7.1       | 10.10.7.2 - 10.10.7.254 | 10.10.7.2 - 10.10.0.152 |

#### Deliverable 02 - Submit a screenshot of your Packet Tracer workspace
> This screenshot shows my packet tracer workplace after setting up my basic unconfigured components.
>
> ![image](https://github.com/user-attachments/assets/5feb77aa-8359-4db7-a95e-b3c0eb74cc76)

#### Deliverable 03 - Submit a screenshot of a PC with a proper DHCP address (config page in PT)

#### Deliverable 04 - Submit a screenshot of PCs on different subnets pinging one another

#### Deliverable 05 - Submit a screenshot of North PC pinging South PC

#### Deliverable 06 - Submit a screenshot of a successful DNS resolution

#### Deliverable 07 - Submit screenshots of any additional configuration


<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>