# Navigation
* Overview
* Objectives
* Completing the lab
    * Part 01 -
* Deliverables
* Further Research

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

* [1841 router](https://www.newfanglednetworks.com/cdn/shop/products/N_13_800x.jpg?v=1473084705).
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

## Deliverables

## Further Research