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
ip address 192.168.25.0 255.255.255.0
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




Configuring Champlain Router