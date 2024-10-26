Border Router
```
enable
conf t
hostname Isaiah-Border-Router1
interface GigabitEthernet0/0
ip address 10.1.1.1 255.255.255.248
no shutdown
exit
exit
copy run start 
```

DataCenter-Router3

```
enable
conf t
hostname Isaiah-DataCenter-Router3
interface GigabitEthernet0/0
ip address 10.1.1.22 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.1.33 255.255.255.252
no shutdown
interface GigabitEthernet0/2
ip address 10.1.1.2 255.255.255.248
no shutdown
exit
exit 
copy run start
```

East-Router2
```
enable
conf t
hostname Isaiah-East-Router2
interface GigabitEthernet0/0
ip address 10.1.1.21 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.20.1 255.255.255.0
no shutdown
exit
exit
copy run start
```
West-Router4
```
enable
conf t
hostname Isaiah-west-Router4
interface GigabitEthernet0/0
ip address 10.1.1.34 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.1.40.1 255.255.255.0
no shutdown
exit
exit
copy run start
```
Isaiah-West-Router4(config)#
Isaiah-West-Router4(config-if)#
Isaiah-West-Router4(config-if)#ip address 10.1.1.34 255.255.255.252
Isaiah-West-Router4(config-if)#
Isaiah-West-Router4(config-if)#exit
Isaiah-West-Router4(config)#
Isaiah-West-Router4(config-if)#
Isaiah-West-Router4(config-if)#ip address 10.1.40.1 255.255.255.0