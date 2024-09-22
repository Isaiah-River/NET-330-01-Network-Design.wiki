# Navigation
* [Overview](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#overview)
* [Objectives](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#objectives)
* [Completing the assignment](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#completing-the-assignment)
    * [Question 1 - Difference between recursive and iterative DNS queries](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#question-1---difference-between-recursive-and-iterative-dns-queries)
    * [Question 2.a - Vulnerabilities of DNS recursion](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#question-2a---vulnerabilities-of-dns-recursion)
    * [Question 2.b - Configuring recursion on an organization's DNS server](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#question-2b---configuring-recursion-on-an-organizations-dns-server)
    * [Question 3 - What are DNS views](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#question-3---what-are-dns-views)
    * [Question 4 - What is IPAM](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#question-4---what-is-ipam)
    * [References](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#references)
* [Submission](https://github.com/Isaiah-River/NET-330-01-Network-Design/wiki/Assignment-04%E2%80%901-%E2%80%90-DNS-Security-Assignment#submission)

## Overview

In this [assignment](https://github.com/user-attachments/assets/26b6be2f-51b1-45ca-b154-619ab0ea63e6), I did some research into DNS, answering various questions about it. 


## Objectives

* Know the difference between recursive and iterative DNS
* Researching vulnerabilities caused by enabling recursive DNS
* Describing how recursions should be set up inside an organization
* Benefits of DNS views
* Research IPAM and why organizations are moving in that direction for managing DHCP and DNS

## Completing the assignment

### Question 1 - Difference between recursive and iterative DNS queries
**The prompt:**
> Research the difference between recursive and iterative DNS queries. In a few sentences, describe the distinction.

**My answer:**
> There are several key differences between recursive and iterative DNS. In a recursive DNS, a client will communicate with one DNS. This domain name server will then contact other DNS servers until an answer has been found, and the original server will return this information to the client. In iterative DNS, a client will attempt to resolve an address with a DNS. After this, the DNS will respond with a referral to another DNS server. The client then communicates with this newly referred DNS directly and this process continues until the address is resolved.


### Question 2.a - Vulnerabilities of DNS recursion
**The prompt:**
> What type of attack can occur as a result of enabling DNS recursion on a DNS server for ANY client on the Internet? Explain how the attack works and provide a reference to where you found information about the type of attack.  Be sure the site where you learn about the attack is reputable.

**My answer:**
> A DNS amplification attack is one potential vulnerability opened up as a result of enabling DNS recursion. A DNS amplification attack is a type of DDoS that takes advantage of an open DNS resolver to overwhelm a network or server (Cloudflare, n.d.). Like most amplification attacks, a DNS amplification attack makes use of a disparity within the consumption of bandwidth between an attacker and the targeted web resource. In this attack, an attacker will spoof their IP with the real address of their target. The attacker then sends a surplus of requests to an open DNS resolver with the goal of receiving large response packets. These response packets end up flooding the target’s surrounding network infrastructure, leading to a denial of service.


### Question 2.b - Configuring recursion on an organization's DNS server
**The prompt:**
> Describe in a few sentences how recursion should be configured on an organization's DNS server (the DNS server that hosts the organization's records as well as provides a lookup service to the organization's local users.)

**My answer:**
> When setting up recursion on an organization's DNS server, several factors should be considered. DNS recursion should only be enabled for trusted clients, such as the organization’s internal network. This can be configured by setting the access control list to restrict recursion to a defined range of IPs. This helps mitigate the risk of certain DNS-based attacks. By making use of the DNSSEC protocol, one can verify that responses originate from the correct authoritative server and avoid certain attacks such as cache poisoning.

### Question 3 - What are DNS views
**The prompt:**
> Research "DNS Views". In a paragraph, describe how they work and the benefits they provide.
**My answer:**
> DNS views allow for a DNS server to return different query responses based on the source of said request. An example of this could be a DNS server that would return internal IP addresses for a domain to users within that domain, while public IP addresses would be returned to external users. This is particularly useful for organizations that have to deal with DNS zones for both internal and external users, as it allows for greater flexibility and control over a DNS server.


### Question 4 - What is IPAM
**The prompt:**
> Research IP Address Management: In a paragraph describe what it is and why many organizations are moving in that direction for managing DNS and DHCP.

**My answer:**
> IP Address Management (IPAM) is a method to plan, track, and manage IP addresses within a network. A wide number of organizations are adopting IPAM methods for managing DNS and DHCP for a variety of reasons. By making use of both DNS and DHCP, IPAM allows for more centralized and efficient control over IP addressing. With IPAM software, administrators can generate dynamic IP inventories, greatly simplifying the difficult task of management in larger networks. IPAM solutions can also automate a variety of tasks such as writing DNS records or configuring DHCP settings reducing the overhead for management. 

### References
> Akamai. (n.d.). What Is Recursive DNS? Akamai. Retrieved September 21, 2024, from https://www.akamai.com/glossary/what-is-recursive-dns
>
> BlueCat Networks. (n.d.). What is IPAM? It's crucial for managing IP addresses. BlueCat Networks. Retrieved September 21, 2024, from https://bluecatnetworks.com/glossary/what-is-ipam/
>
> Cloudflare. (n.d.). DNS amplification DDoS attack. Cloudflare. Retrieved September 21, 2024, from https://www.cloudflare.com/learning/ddos/dns-amplification-ddos-attack/
>
> Geeky much! (2021, May 8). DNS Queries — Recursive and Iterative. Medium. Retrieved September 21, 2024, from https://medium.com/networks-security/dns-queries-recursive-and-iterative-cdb73e290299
>
> infoblox. (n.d.). Chapter 18 DNS Views. infoblox. Retrieved September 21, 2024, from https://docs.infoblox.com/space/NAG8/22280613/Chapter+18+DNS+Views
>
> Vercara Team. (2023, September 8). Securing Your Recursive DNS Server. Vercara. Retrieved September 21, 2024, from https://vercara.com/resources/securing-your-recursive-dns-server

## Submission
My submission can be viewed [here](https://github.com/user-attachments/files/17090594/Assignment.04-1.-.DNS.Security.Assignment.pdf).

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>