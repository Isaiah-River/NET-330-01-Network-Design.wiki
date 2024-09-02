# Navigation
* [Overview]()
* [Objectives]()
* [Completing the assignment]()

## Overview


## Objectives

## Completing the assignment

### Question 01 - Subnetting table

**The prompt:**
> Review the following diagram:
> ![image](https://github.com/user-attachments/assets/c061ad2d-2676-469e-ba0d-60b2fce99d31)
> 
> Please complete the following table with these requirements:
> * Select the most efficient subnet mask for each subnet.
>
> | Location         | Network Address | Subnet Mask | CIDR Notation | First Usable IP | Last Usable IP |
> |------------------|-----------------|-------------|---------------|-----------------|----------------|
> | Main Office      | 192.168.0.0     |             |               |                 |                |
> | Research Lab     |                 |             |               |                 |                |
> | Manufacturing    |                 |             |               |                 |                |
> | Sales Office     |                 |             |               |                 |                |
> | Telecommuter VPN |                 |             |               |                 |                |

**My answer:**

> | Location         | Network Address | Subnet Mask   | CIDR Notation | First Usable IP | Last Usable IP |
> |------------------|-----------------|---------------|---------------|-----------------|----------------|
> | Main Office      | 192.168.0.0     | 255.255.252.0 | /22           | 192.168.0.1     | 192.168.3.254  |
> | Research Lab     | 192.168.4.0     | 255.255.254.0 | /23           | 192.168.4.1     | 192.168.5.254  |
> | Manufacturing    | 192.168.6.0     | 255.255.254.0 | /23           | 192.168.6.1     | 192.168.7.254  |
> | Sales Office     | 192.168.8.0     | 255.255.255.0 | /24           | 192.168.8.1     | 192.168.8.254  |
> | Telecommuter VPN | 192.168.9.0     | 255.255.255.0 | /24           | 192.168.9.1     | 192.168.9.254  |

### Question 02 - 

The prompt:
> Review the following diagram:
>
> ![image](https://github.com/user-attachments/assets/b484942d-7556-4fc5-a6a0-74c7679f4e98)
>
> Please complete the following table with these requirements:
>
> * Select the most efficient subnet mask for each subnet.
>
> | Location    | Network Address | CIDR Notation | First Usable IP | Last Usable IP |
> |-------------|-----------------|---------------|-----------------|----------------|
> | Foster Hall | 216.93.144.0    |               | 216.93.144.1    |                |
> | Skiff 100   | 216.93.145.0    |               | 216.93.145.1    |                |
> | Joyce 310   |                 |               |                 |                |


My answer:

### Question 03 - 

The prompt:
> Consider the network 162.241.216.0/21.
>
> How many usable (host) IP's does the customer have on this network? 
>
> What is the first usable IP? 
>
> What is the last usable IP? 
>
> What is this network's broadcast address? 
>
My answer:
> How many usable (host) IP's does the customer have on this network? 
>
> 2046
>
> What is the first usable IP? 
>
> 162.241.216.1
>
> What is the last usable IP? 
>
> 162.241.223.254
>
> What is this network's broadcast address? 
>
> 162.241.223.255

## Submission
My submission can be viewed [here](https://github.com/user-attachments/assets/0e2bd2e2-79ec-4c50-ad2a-46c4d5c8b695).

