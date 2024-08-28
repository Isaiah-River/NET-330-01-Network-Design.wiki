# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#hardware)
    * [Part 01 - Hooking up our hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-01---hooking-up-our-hardware)
    * [Part 02 - Connecting to our router's console](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-02---connecting-to-our-routers-console)
    * [Part 03 - Configuring our router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-03---configuring-our-router)
    * [Part 04 - Configuring Kali & testing our setup](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#part-04---configuring-kali--testing-our-setup)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#deliverables)
    * [Deliverable 01 - Submit a screenshot of a successful ping from Foster-Laptop to Skiff-Server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab#deliverable-01---submit-a-screenshot-of-a-successful-ping-from-foster-laptop-to-skiff-server)
## Overview

In this [lab](https://github.com/user-attachments/assets/f03473b4-2040-4217-95e1-7c12fce3937b), we did some basic hands-on review by hooking up a CNCS router to two switches. We then connecting a Kali VM to each of these switches, and configured each VM as well as the router so that each of VMs would be able to ping one another.

## Objectives

* Connect gear properly.
* Configure the CNCS router.
* Boot into Kali off of USB sticks.
* Configure each Kali VM.
* Successfully ping each VM.

## Completing the lab

### Hardware:

* One [1841 router](https://www.newfanglednetworks.com/cdn/shop/products/N_13_800x.jpg?v=1473084705).
* Two 2960 switches. For simplicity, we are using [small Netgear switches](https://www.netgear.com/cid/fit/1024x633/to/jpg/https/www.netgear.com/media/Image_1_tcm148-112174.png).
* Laptop & server are Ireland Workstations booted to [Kali Linux Thumbdrives](https://www.kali.org/docs/usb/live-usb-install-with-windows/).

### Part 01 - Hooking up our hardware

To start this lab, we cabled our 1841 router, and our two Netgear switches with power and ethernet cables. Despite two small issues where we had forgotten to flip the power switch on an extension cable, and one where an ethernet cable was slightly loose, we were ready to move onto configuring our router. 

### Part 02 - Connecting to our router's console

With our hardware wired up, we moved onto connecting to our router's console. In order to do this, we wired up a serial console cable into the our router's console port, and into our Workstation. From here we opened up device manager, and took not of what COM port our serial console cable was using (COM3 in our case). We then opened up PuTTY, and changed our connection type to serial, and set our serial line to COM3. 

![image](https://github.com/user-attachments/assets/95376447-520e-4d65-b3ce-d20cde5b4020)

After this we went to the serial tab underneath connection. Here we ensured our settings were as follows:
```
Serial Line to Connect: COM3
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
```

![image](https://github.com/user-attachments/assets/6e93b532-9988-4c99-b60c-4bcff2ea0a0d)

After this we hit open, successfully connected into our router, and selected no for the auto-setup options. With this done we were ready to configure our router.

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

![image](https://github.com/user-attachments/assets/5ace9d93-4c3e-4659-a3a7-10527f6bcd97)

![image](https://github.com/user-attachments/assets/8fc8f7a8-5c72-43bf-91af-52d6604586f9)

![image](https://github.com/user-attachments/assets/6f60923b-4825-4ba3-b1b3-f4cf93943da4)

![image](https://github.com/user-attachments/assets/1b0db118-d152-4953-bb48-358bc464700e)

This concluded the configuration for our router. Now we would go onto configuring our Kali VMs, and testing our setup to ensure that both Kali VMs would be able to ping each other.

### Part 04 - Configuring Kali & testing our setup

With our router configured, we needed to boot into Kali on our two wired up workstations. To do this, we plugged our two USB drives into these workstations, and restarted them. On bootup we pressed F10 key during the NUC splash screen. We then went underneath the boot menu, and selected UEFI Vendor Product Code 2. When prompted with a menu, we then selected the first option from the menu, “Live System (amd64)”. Once into our Kali VMs, we opened up terminal. Here we used the following command to open network manager to update our ethernet settings and hostname:

```
# Open Network Manager.
nmtui
```

We set the hostname appropriate to each VM and the ethernet they were connected to, as well as the IPv4 address. The VM cabled to FastEthernet0/0 was named Foster-Laptop, and was given an IP address of 192.168.3.1, and the VM cabled to FastEthernet0/1 was named Skiff-Server and was given an IP address of 192.168.1.1. After this, we exited network manager, and we updated our network settings by running the following commands:

```
# Elevate to root.
sudo -i

# Restart networking.
systemctl restart networking
```

With this finished we finally tried pinging Skiff-Server from Foster-Laptop, and vis-versa. We took a photo of these for our deliverable.

![image](https://github.com/user-attachments/assets/e67145d6-7a5e-47e5-96e6-4b2f1fcb424b)
![image](https://github.com/user-attachments/assets/3bd5bf84-3f86-4b63-b9b6-25bc68644028)

## Deliverables
My submission can found [at this link here](https://github.com/user-attachments/files/16783741/Lab.1-1_.Simple.Network.Hardware.-.Isaiah.River.docx).


#### Deliverable 01 - Submit a screenshot of a successful ping from Foster-Laptop to Skiff-Server.
> These screenshots shows a successful ping from our Foster-Laptop to the Skiff-Server after a successful configuration.
>
> ![image](https://github.com/user-attachments/assets/e67145d6-7a5e-47e5-96e6-4b2f1fcb424b)
>
> This screenshot indicates a successful ping from the Foster laptop to the Skiff server.
> 
> ![image](https://github.com/user-attachments/assets/3bd5bf84-3f86-4b63-b9b6-25bc68644028)
>
> This screenshot indicates a successful ping from the Skiff server to the Foster Laptop.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>