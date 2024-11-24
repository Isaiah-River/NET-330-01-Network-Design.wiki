Configuring interfaces
Champlain Server IP address of 172.16.64.100 and a subnet of 255.255.255.0

Middlebury Server IP address of 192.168.25.50 and a subnet of 255.255.255.0

Champlain Router
```
enable 
configure terminal
interface FastEthernet0/0
ip address 216.93.144.2 255.255.255.0
no shutdown
interface FastEthernet0/1
ip address 172.16.84.1 255.255.255.0
no shutdown
exit 
ip route 0.0.0.0 0.0.0.0 216.93.144.1
```

Middlebury Router
```
enable 
configure terminal
interface FastEthernet0/0
ip address 140.230.18.2 255.255.255.0
no shutdown
interface FastEthernet0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 140.230.18.1
```

VTEL ISP
```
enable 
configure terminal
interface FastEthernet0/0
ip address 216.93.144.1 255.255.255.0
no shutdown
interface FastEthernet0/1
ip address 140.230.18.1 255.255.255.0
no shutdown
exit
```

Test connectivity

![image](https://github.com/user-attachments/assets/84bb491c-a123-4189-94eb-47b3ffe5a510)



Configuring Champlain Router

```
enable
conf t
access-list 110 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 140.230.18.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 110
exit
interface FastEthernet0/0
crypto map VPN-MAP
```

Configure Middlebury Router
```
enable
conf t
access-list 110 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 216.93.144.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 110
exit
interface FastEthernet0/0
crypto map VPN-MAP
```


Ping Middlebury server from Champlain Server

![image](https://github.com/user-attachments/assets/1ac5dc8f-4177-4d3a-abf8-0133a6a0ff1a)


Submit a screenshot

![image](https://github.com/user-attachments/assets/4d17f0da-267b-40b6-9db0-c95e1cf135e9)

![image](https://github.com/user-attachments/assets/3c834fce-ba2d-4a84-b8be-cf4c9a0705f7)

