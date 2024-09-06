# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#objectives)
* [Completing the assignment](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#completing-the-assignment)
    * [Question 1 - Importance of subnetting](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-1---importance-of-subnetting)
    * [Question 2 - IP table](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-2---ip-table)
    * [Question 3 - Valid IP addressing](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-3---valid-ip-addressing)
    * [Question 4 - Router requirement](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-4---router-requirement)
    * [Question 5 - Valid IP addressing (continued)](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-5---valid-ip-addressing-continued)
    * [Question 6 - Router requirement (continued)](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Subnetting-Homework#question-6---router-requirement-continued)

## Overview

In this [assignment](https://github.com/user-attachments/assets/22c79d3f-1bf8-4050-80aa-dded338e10c5), 

## Objectives

## Completing the assignment

### Question 1 - Importance of subnetting
**The prompt:**
> Do some research on the following question: Why is subnetting important/valuable?
>
>List THREE reasons as bullet points, with a sentence or two explaining each. Cite the source of each point.

**My answer:**

### Question 2 - IP table
**The prompt:**
> You are designing the network for a small hospital.  Your internal address network is 10.16.0.0/16
>
>Please complete the following table, using the subnet mask that is greater but as close to the host requirements as possible.
>
>Host Ranges are the available host IPs for that network - e.g. 10.16.2.1 to 10.16.3.254
>
> | VLAN  | Host Needed | Network | Subnet Mask | Host Ranges |
> |-------|-------------|---------|-------------|-------------|
> | Admin | 200         |         |             |             |
> | Care  | 400         |         |             |             |
> | Psych | 200         |         |             |             |
> | Guest | 600         |         |             |             |

**My answer:**
> | VLAN  | Host Needed | Network   | Subnet Mask   | Host Ranges             |
> |-------|-------------|-----------|---------------|-------------------------|
> | Admin | 200         | 10.16.6.0 | 255.255.255.0 | 10.16.6.1 - 10.16.6.254 |
> | Care  | 400         | 10.16.4.0 | 255.255.254.0 | 10.16.4.1 - 10.16.5.254 |
> | Psych | 200         | 10.16.7.0 | 255.255.255.0 | 10.16.7.0 - 10.16.7.254 |
> | Guest | 600         | 10.16.0.0 | 255.255.252.0 | 10.16.0.1 - 10.16.3.254 |

### Question 3 - Valid IP addressing 
**The prompt:**
>Is this a valid IP Address?
>
>153.104.7.255/24
>
>Explain why or why not

**My answer:**

### Question 4 - Router requirement
**The prompt:**
> Is a router needed for these two IPs to communicate?
>
> 153.104.21.200/22
>
> 153.104.23.100/22
>
> Explain why or why not

**My answer:**

### Question 5 - Valid IP addressing (continued) 
**The prompt:**
> Is this a valid IP Address?
>
> 153.104.27.1/23
>
> Explain why or why not

**My answer:**

### Question 6 - Router requirement (continued)
**The prompt:**
> Is a router needed for these two IPs to communicate?
>
> 153.104.21.200/27
>
> 153.104.33.100/27
>
> Explain why or why not

**My answer:**