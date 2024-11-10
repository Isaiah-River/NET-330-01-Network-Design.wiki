Ping the various PCs and Servers to ensure connectivity
![image](https://github.com/user-attachments/assets/5ff69054-a26d-4358-846f-5e4e680ffcdc)

Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
R3
```
enable
conf t
ip access-list standard STND-1


deny 192.168.11.0 0.0.0.255
permit any
exit
int serial 0/0/0

ip access-group STND-1 in

exit
copy run start
```

Test the ACL by pinging from PC3 to PC5. Since the ACL is designed to block traffic with source addresses from the 192.168.11.0/24 network, PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10).

![image](https://github.com/user-attachments/assets/b282bcc4-fd51-4a52-9e9e-e8fae9f3799e)


Block network 192.168.10.0/24 from reaching the Internet.
R2
```
enable
conf t
ip access-list extended EXTEND-1

deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
int Serial 0/0/0
ip access-group EXTEND-1 out
```

![image](https://github.com/user-attachments/assets/3462a3ee-011c-461d-8854-66d23557a18e)


Bonus activities
Deny ISP Access to File Server
R1
```
enable
conf t

ip access-list extended Bonus1
deny ICMP 200.200.200.0 0.0.0.255 host 192.168.20.210
exit
interface Serial 0/2/0
ip access-group Bonus1 in
```

![image](https://github.com/user-attachments/assets/c33d62e0-9cd2-4024-aecd-97dbfaf6a929)


Bonus 2
r1
```
ip access-list extended Bonus2
permit tcp any host 192.168.20.200 eq 25
permit tcp any host 192.168.20.200 eq 110
permit tcp any host 192.168.20.200 eq 143
deny ip any host 192.168.20.200
exit
int FastEthernet 0/0
ip access-group Bonus2 in
```