# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#hardware)
    * [Part 01 - Hooking up our hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-01---hooking-up-our-hardware)
    * [Part 02 - Connecting to our router's console](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-02---connecting-to-our-routers-console)
    * [Part 03 - Configuring our router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-03---configuring-our-router)
    * [Part 04 - Configuring Kali](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-04---configuring-kali)
    * [Part 05 - Configuring the Skiff Server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-05---configuring-the-skiff-server)
    * [Part 06 - Setting an IP helper to relay DHCP requests](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-06---setting-an-ip-helper-to-relay-dhcp-requests)
    * [Part 07 - Testing out our setup](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#part-07---testing-out-our-setup)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#deliverables)
    * [Deliverable 01 - Submit a screenshot of "ip addr" command on Foster Laptop showing the DHCP assignment](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#deliverable-01---submit-a-screenshot-of-ip-addr-command-on-foster-laptop-showing-the-dhcp-assignment)
    * [Deliverable 02 - Submit a screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on the Skiff Server showing DHCP lease](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-03%E2%80%901-%E2%80%90-Simple-DHCP-Relay-Hardware-Lab#deliverable-02---submit-a-screenshot-of-the-contents-of-varlibdhcpdhcpdleases-on-the-skiff-server-showing-dhcp-lease)

## Overview
In [this lab](https://github.com/user-attachments/assets/f9eaf79a-476a-4858-994f-c66f8c1f7cc5), we worked in groups to recreate a scaled-down version of Lab 2-1 with actual hardware. We set up a simple DHCP server with a relay agent to forward DHCP packets to a DHCP server found on a different switch.

## Objectives
* Configuring a router
* Setting up an ISC DHCP server on Kali Linux:
    * Installation
    * Specifying the interface DHCPd should listen to
    * Defining IP ranges
    * Setting up an IP listener on a router to forward DHCP packages across switches
* Configuring a Kali workstation to receive an IP through DHCP
* Viewing DHCP leases


## Completing the lab
### Hardware:
* 1x [1841 Router](https://github.com/user-attachments/assets/850580ee-bab5-472d-86a2-fb2aca076c5f)
* 2x [Small Netgear Switches](https://github.com/user-attachments/assets/1d4023fc-2b7b-4ffe-abde-5f62186c583b)
* 2x Workstations Booted Into [Kali Linux Thumbdrives](https://www.kali.org/docs/usb/live-usb-install-with-windows/)
* 1x [Cisco Console Cable](https://github.com/user-attachments/assets/17f5c967-f745-4812-9c38-bf709473b40c)
* 4x [Ethernet Cables](https://github.com/user-attachments/assets/d0a0eb91-9e1d-4b01-8b7e-69ca8cc11829)

### Part 01 - Hooking up our hardware
To start this lab, we cabled our 1841 router and two Netgear switches with power and ethernet cables. We left our lab cable inside our Skiff server so that we would be able to install the ISC DHCP Server service later down the line.

![Image](https://github.com/user-attachments/assets/cc1fb8be-92a4-4d1d-af40-ef21d7af77bc)

With our gear hooked up, we moved on to configuring our router.

### Part 02 - Connecting to our router's console

With our hardware wired up, we moved on to connecting to our router's console. To do this, we wired up a serial console cable into our router's console port, and into our Workstation. From here we opened up Device Manager and took note of what COM port our serial console cable was using (COM3 in our case). We then opened up PuTTY and changed our connection type to serial, and set our serial line to COM3. 

![image](https://github.com/user-attachments/assets/95376447-520e-4d65-b3ce-d20cde5b4020)

After this, we went to the serial tab underneath the connection. Here we ensured our settings were as follows:
```
Serial Line to Connect: COM3
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
```

![image](https://github.com/user-attachments/assets/6e93b532-9988-4c99-b60c-4bcff2ea0a0d)

After this we hit open, successfully connected to our router, and selected no for the auto-setup options. With this done we were ready to configure our router.

### Part 03 - Configuring our router


We started configuring our router by running the following commands:

```
# Elevate terminal
enable

# Enter configuration terminal
conf t

# Set hostname
hostname CNCS-Router
```

![image](https://github.com/user-attachments/assets/6313a73a-60e5-4997-8e79-ebc441268817)

From here it was time to adjust our ethernet ports:

```
# Select the port 0/0, this will be the port for the Foster end of things.
int FastEthernet0/0

# Set the IP address to 192.168.3.1 with a /24 subnet.
ip address 192.168.3.1 255.255.255.0

# Enable the interface.
no shutdown

# Exit out of adjusting interface 0/0.
exit

# Select the port 0/1, this will be the port for the Skiff end of things.
int FastEthernet0/1

# Set the IP address to 192.168.3.1 with a /24 subnet.
ip address 192.168.1.1 255.255.255.0

# Enable the interface.
no shutdown

# Exit out of the configuration terminal.
exit
exit

# Check the running configuration to ensure that everything has been configured properly.
show running-config
```

### Part 04 - Configuring Kali

With our router configured, we needed to boot into Kali on our two wired-up workstations. To do this, we plugged our two USB drives into these workstations and restarted them. On boot up, we pressed the F10 key during the NUC splash screen. We then went underneath the boot menu and selected UEFI Vendor Product Code 2. When prompted with a menu, we then selected the first option from the menu, “Live System (amd64)”. Once into our Kali VMs, we opened up a terminal. Here we used the following command to open Network Manager to update our ethernet settings and hostname:

```
# Open Network Manager.
nmtui
```

We set the hostname appropriate to each VM and the ethernet they were connected to, as well as the IPv4 address. The VM cabled to FastEthernet0/0 was named Foster-Laptop, and was set to retrieve an IP address automatically, and the VM cabled to FastEthernet0/1 was named Skiff-Server and was given an IP address of 192.168.1.1. After this, we exited Network Manager, and updated our network settings by running the following commands:

```
# Elevate to root.
sudo -i

# Restart networking.
systemctl restart networking
```

I then moved to finishing up the configuration on the Skiff Server.

### Part 05 - Configuring the Skiff Server

Going back to the Skiff Server, I opened up a terminal and ran the following commands to install ISC DHCP services:

```
# Update packages
sudo apt update

# Install the ISC DHCP service
sudo apt install isc-dhcp-server
```

I then disconnected the ethernet from the Ireland lab connection and swapped it with the connection hooked up to the router. I then went back into my terminal and ran the following command to ensure that my new IP was in effect:

```
# Display IP information
ip addr
```

![image](https://github.com/user-attachments/assets/4d022efd-832a-477e-a385-fd9084d53aaf)

With the IP address properly set, I configured the ISC DHCP service by running the following commands:

```
# Open the ISC DHCP server file
sudo vi /etc/default/isc-dhcp-server

# Update the line "INTERFACESv4="
INTERFACESv4="eth0"

# Save and quit vi 
:wq

# Edit the configuration file
sudo vi /etc/dhcp/dhcpd.conf

# Add the following content to the bottom of the file

subnet 192.168.1.0 netmask 255.255.255.0 {

    range 192.168.1.200 192.168.1.205;

    option routers 192.168.1.1;

}

subnet 192.168.3.0 netmask 255.255.255.0 {

    range 192.168.3.200 192.168.3.205;

    option routers 192.168.3.1;

}

# Save and quit vi 
:wq

# Start the ISC DHCP server
sudo systemctl start isc-dhcp-server
```

![image](https://github.com/user-attachments/assets/5160e8a4-390f-408a-9266-f976a6fff453)

### Part 06 - Setting an IP helper to relay DHCP requests

Going back to the router, I ran the following commands to set an IP helper address on the Foster interface:

```
# Enter the configuration terminal
configurae terminal

# Select the Foster interface 
interface FastEthernet 0/0

# Set an IP helper address
ip-helper 192.168.1.100
```

![image](https://github.com/user-attachments/assets/10dc01a5-21f3-491c-9e3f-064d60b58448)

With this finished, we went on to test our setup and capture our deliverables.

### Part 07 - Testing out our setup

To test our setup, we went on the Foster Laptop and ran the command `ip addr` to display our IP information to ensure that we were receiving a DHCP address. I took a screenshot of this for my first deliverable:

![image](https://github.com/user-attachments/assets/2cde7246-ec91-475f-8990-1e944a7c0e94)

## Deliverables
My submission can be found at [this link here](https://github.com/user-attachments/files/16949636/Lab.03.1.Simple.DHCP.Relay.Hardware.Lab.docx).

#### Deliverable 01 - Submit a screenshot of "ip addr" command on Foster Laptop showing the DHCP assignment

> This screenshot shows us running the `ip addr` command from the Foster Laptop to showcase it is receiving a DHCP IP:
>
> ![image](https://github.com/user-attachments/assets/2cde7246-ec91-475f-8990-1e944a7c0e94)

#### Deliverable 02 - Submit a screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on the Skiff Server showing DHCP lease

> This screenshot shows me running the command `cat /var/lib/dhcp/dhcpd.leases` to view the DHCP lease for the Foster Laptop's IP.
>
> ![image](https://github.com/user-attachments/assets/a218cdc8-1ad7-43db-9a84-c24db1f8609c)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>