# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#objectives)
* [Completing the lab](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#completing-the-lab)
    * [Hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#hardware)
    * [Part 01 - Setting up and cabling hardware](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#part-01---setting-up-and-cabling-hardware)
    * [Part 02 - Configuring the CNCS Router](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#part-02---configuring-the-cncs-router)
    * [Part 03 - Configuring the Foster Laptop and Skiff Server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#part-03---configuring-the-foster-laptop-and-skiff-server)
    * [Part 04 - Traffic analysis](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#part-04---traffic-analysis)
* [Deliverables](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#deliverables)
    * [Deliverable 01 - Screenshot of a successful ping from Foster Laptop to Skiff Server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#deliverable-01---screenshot-of-a-successful-ping-from-foster-laptop-to-skiff-server)
    * [Deliverable 02 - Screenshot of Details of a HTTP packet](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%903-%E2%80%90-Packet-Tracer-Review-%E2%80%90-Class-Lab#deliverable-02---screenshot-of-details-of-a-http-packet)

## Overview

In this [lab](https://github.com/user-attachments/assets/93c52dc2-dcf1-4872-9702-5c59e16b8f2a), I did what was essentially a repeat of [Lab 01-1](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Lab-01%E2%80%901-%E2%80%90-Simple-Network-Hardware-Lab), except this time doing my work in packet tracer instead of physically.

## Objectives

* Wire and power hardware properly.
* Configure the CNCS router.
* Configure both laptop and server
* Successfully ping the server from the laptop.
* Analyze details of an HTTP packet.

## Completing the lab
### Hardware:
* One [1841 CNCS Router](https://github.com/user-attachments/assets/4bde99df-537f-4ebf-a18c-93e43904e5c8)
* Two [2960-24TT Switches](https://github.com/user-attachments/assets/3f3e0359-1ea4-47ed-89e7-fbc1ebd7a033)
* One Laptop-PT
* One Server-PT
* Four Straight Through Cables.

### Part 01 - Setting up and cabling hardware

I started this lab by booting up Packet Tracer. From here I dragged the router, the two switches, and finally the server and laptop onto the working area. I then named each of them appropriately.

![image](https://github.com/user-attachments/assets/1b573353-f98b-4ded-84ed-9df6ec524a34)

I then selected a straight through cable, and cabled FastEthernet0/0 on the CNCS switch to GigabyteEthernet0/1 on the Foster Switch. I then cabled FastEthernet0/1 on the CNCS switch to GigabyteEthernet0/1 on the Skiff switch. I then cabled the GigabyteEthernet0/2 on the Foster switch to the Foster Laptop. Finally I cabled the GigabyteEthernet0/2 on the Skiff switch to the Skiff Server.

![image](https://github.com/user-attachments/assets/04464a7b-f4db-48cb-bdf8-6b61df666146)

With everything cabled I was ready to move onto configuring my router.

### Part 02 - Configuring the CNCS Router

I started configuring the CNCS router by double clicking it in the working zone. I then went to the CLI tab, and hit enter to skip the initial configuration dialogue. I then used the following commands to start configuring the router:

```
# Elevate terminal
enable

# Enter configuration terminal
conf t

# Set hostname
hostname CNCS-Router
```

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

With my router configured I went on to configuring the Foster Laptop and Skiff Server.

### Part 03 - Configuring the Foster Laptop and Skiff Server

In order to configure the Foster Laptop, I double clicked it within the working area, and selected the desktop tab. From here I selected IP Configuration. I then gave it an IPv4 address to 192.168.3.2, a /24 subnet mask, and a default gateway of 192.168.3.1. 

![image](https://github.com/user-attachments/assets/799da36a-8e47-44e0-9650-d50f935c18df)

I then repeated this process on the Skiff Server, giving it a IPv4 of 192.168.1.2, and a default gateway of 192.168.1.1.

![image](https://github.com/user-attachments/assets/04017646-fa78-4876-9e11-43d2c3c13e26)

With my configuration finished, I opened up the Foster Laptop window, navigated to Desktop, and select Command Prompt. Here I ran the command `ping 192.168.1.2 -n 1`. I screenshot the successful ping for my first deliverable. 

![image](https://github.com/user-attachments/assets/fb70e6f6-7a30-4c9a-9527-d62a4fdf2638)

### Part 04 - Traffic analysis

For this next part I had to analyze packet information. I started by going into simulation mode by selecting the stop watch in the bottom right corner. After this I went to the Foster Laptop, and underneath the desktop tab I opened up web browser. I then entered the address of the Skiff Server (192.168.1.2) and hit go. This causes a packet to start traveling from the Foster Laptop.

![image](https://github.com/user-attachments/assets/e5cccfed-2388-4881-b492-e3785b2f350d)

From here I moved forward hop by hop to complete the TCP handshake, and went forward to find an HTTP packet. I then took a snapshot of the HTTP packet's details for my second deliverable.

![image](https://github.com/user-attachments/assets/0cce88ee-52dd-4032-b211-46fa473eb666)

With my deliverables captured, I moved onto getting some practice saving my router's configuration.

### Part 05 - Practice saving router configuration

I started by returning to real-time mode by selecting the clock in the bottom right. After this I double clicked the CNCS router, went to the config tab, and saved the NVRAM. 

![image](https://github.com/user-attachments/assets/02f1a482-af57-41f8-9173-a9d38e88c80e)

Alternatively, I could have gone to the CLI tab and run the following command to copy my current running-config to my startup-config:

```
copy running-config startup-config
```

After this I powered off, and powered on my router, and pressed the fast forward button to get the links back. Once everything was up, I went back to the CLI tab and ensured that each interface was still assigned with an IP address:

```
# Elevate CLI
enable

# Check the running configuration
show running-config
```

![image](https://github.com/user-attachments/assets/2bbe4e50-47ac-4409-9d54-ccd80f6ef530)

## Deliverables
My submission can found [at this link here](https://github.com/user-attachments/files/16787209/Lab.1-3.Packet.Tracer.Review-Class.Lab.-.Isaiah.River.docx).


#### Deliverable 01 - Screenshot of a successful ping from Foster Laptop to Skiff Server.
> This deliverable showcases a successful ping from the Foster Laptop (192.168.3.2) to the Skiff Server (192.168.1.2).
>
> ![image](https://github.com/user-attachments/assets/fb70e6f6-7a30-4c9a-9527-d62a4fdf2638)

#### Deliverable 02 - Screenshot of Details of a HTTP packet.
> This deliverable shows the details of an HTTP packet after sending a web request from Foster's laptop to Skiff's server.
>
> ![image](https://github.com/user-attachments/assets/e6e77a93-1272-4bf7-abab-700f179dcc11)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>