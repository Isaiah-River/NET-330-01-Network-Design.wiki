# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#objectives)
* [Completing the assignment](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#completing-the-assignment)
    * [Question 1 - IP table review](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#question-01---ip-table-review)
    * [Question 2 - More IP table review](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#question-02---more-ip-table-review)
    * [Question 3 - Subnetting review](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Activity#question-03---subnetting-review)

## Overview

In this [assignment](https://github.com/user-attachments/assets/5d6a8fd0-7b5c-417a-8184-9c604177130a), I reviewed subnetting by completing some IP tables.

## Objectives

* Determine the most efficient subnet mask to use.
* Calculate and complete IP tables.

## Completing the assignment

### Question 01 - IP table review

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
> | Main Office      | 192.168.0.0     | `255.255.252.0` | `/22`           | `192.168.0.1`     | `192.168.3.254`  |
> | Research Lab     | `192.168.4.0`     | `255.255.254.0` | `/23`           | `192.168.4.1`     | `192.168.5.254`  |
> | Manufacturing    | `192.168.6.0`     | `255.255.254.0` | `/23`           | `192.168.6.1`     | `192.168.7.254`  |
> | Sales Office     | `192.168.8.0`     | `255.255.255.0` | `/24`           | `192.168.8.1`     | `192.168.8.254`  |
> | Telecommuter VPN | `192.168.9.0`     | `255.255.255.0` | `/24`           | `192.168.9.1`     | `192.168.9.254`  |

### Question 02 - More IP table review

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

> | Location    | Network Address | CIDR Notation | First Usable IP | Last Usable IP |
> |-------------|-----------------|---------------|-----------------|----------------|
> | Foster Hall | 216.93.144.0    | `/24`           | 216.93.144.1    | `216.93.144.254` |
> | Skiff 100   | 216.93.145.0    | `/27`           | 216.93.145.1    | `216.93.145.30`  |
> | Joyce 310   | `216.93.145.32`   | `/27`           | `216.93.145.33`   | `216.93.145.62`  |

### Question 03 - Subnetting review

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
> `2046`
>
> What is the first usable IP? 
>
> `162.241.216.1`
>
> What is the last usable IP? 
>
> `162.241.223.254`
>
> What is this network's broadcast address? 
>
> `162.241.223.255`

## Submission
My submission can be viewed [here](https://github.com/user-attachments/assets/0e2bd2e2-79ec-4c50-ad2a-46c4d5c8b695).

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>