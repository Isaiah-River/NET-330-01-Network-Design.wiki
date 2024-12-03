Champlain College Router
```
enable
conf t
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
exit
ipv6 unicast-routing
```
![image](https://github.com/user-attachments/assets/44a317c3-ecf0-409c-8479-789b310d660c)

![image](https://github.com/user-attachments/assets/461c2217-5e3e-4940-829d-a9e27d457544)


Middlebury College Router
```
enable
conf t
ipv6 general-prefix midd-pre 2001:1890:139D::/64
interface fastethernet0/1
ipv6 address 2001:1890:139D::/64
no shutdown
exit
ipv6 unicast-routing
```

![image](https://github.com/user-attachments/assets/76b1d1a8-518f-4847-8cf6-293d8193b742)

![image](https://github.com/user-attachments/assets/ab1b75d9-c5bb-4285-85b0-a04d87b9da45)

VTEL
```
enable
conf t
ipv6 unicast-routing
int FastEthernet 0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit
do show ipv6 interface brief
```
![image](https://github.com/user-attachments/assets/411cb805-0b0f-489c-b351-e91aa7b8232f)

Champlain College Router
```
enable
conf t
interface fastEthernet 0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
```
![image](https://github.com/user-attachments/assets/94c10c55-c57d-4496-849c-56c80c8cd1a3)

Middlebury Router
```
enable
conf t
interface fastEthernet 0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
```
![image](https://github.com/user-attachments/assets/5780e628-fcf3-4d5a-bcb8-0b5ec509c08b)


Enable rip on the routers interfaces
Champlain College router
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
interface FastEthernet 0/1
ipv6 rip process1 enable
```

Middlebury router
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
interface FastEthernet 0/1
ipv6 rip process1 enable
```

VTEL router
```
enable
conf t
interface FastEthernet 0/0
ipv6 rip process1 enable
```

I then pinged successfully pinged the Middlebury host from the Champlain host
![image](https://github.com/user-attachments/assets/d64c98f8-0640-46ba-b33b-8a1d5056cb1a)



