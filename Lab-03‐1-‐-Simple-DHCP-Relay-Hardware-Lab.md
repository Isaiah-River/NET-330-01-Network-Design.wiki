# Navigation
## Overview
In [this lab](https://github.com/user-attachments/assets/f9eaf79a-476a-4858-994f-c66f8c1f7cc5), we worked in groups to recreate a scaled-down version of Lab 2-1 with actual hardware.

## Objectives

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

We set the hostname appropriate to each VM and the ethernet they were connected to, as well as the IPv4 address. The VM cabled to FastEthernet0/0 was named Foster-Laptop, and was given an IP address of 192.168.3.1, and the VM cabled to FastEthernet0/1 was named Skiff-Server and was given an IP address of 192.168.1.1. After this, we exited Network Manager, and updated our network settings by running the following commands:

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
```

Here I updated the line `INTERFACESv4=` to `INTERFACESv4="eth0"`
### Part 06 -

## Deliverables
My submission can be found at this link here.