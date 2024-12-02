To start this lab, I downloaded two base VMs. I then copied the CentOS-apache-base VM so that I would be able to have two VMs. I then opened each of these within VMware Workstation, and powered them on. I renaming the copies to VMs to Server 1 and Server 2. On each of these I ran the `dhclient` command to get an IP address. I then ran `ip addr` to show my IP address, and ensured that the two servers had connectivity. 

![{7DCD62B8-29BC-44A4-A772-B80A0A5EEAAE}](https://github.com/user-attachments/assets/a1823fd5-dfed-4c6b-b378-3f203e4b60b8)

![{8F84AC06-CA7B-4074-A6EB-4B6065E4207D}](https://github.com/user-attachments/assets/18215725-a6eb-4fbc-b2d9-0d95f223f5e7)

Once confirming I could ping across these VMs I created an index file with my name and server number within /var/www/html, and started each of their apache servers by running the `systemctl start httpd` command, and ensured that my workstation could navigate to these addresses:

![{F03AF278-54DB-4ABC-8ECB-93B2E3AAF344}](https://github.com/user-attachments/assets/facac354-f6d2-4172-b629-342f3801a5c2)


![{3C9E845F-35FF-4469-806E-2E1F511F4205}](https://github.com/user-attachments/assets/6fcf8d51-91be-4cea-8f41-38f2f151e98a)
