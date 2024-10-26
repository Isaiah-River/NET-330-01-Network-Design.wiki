### Configuring Routers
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

### Configuring end devices

With my routers configured, I moved on and configured the end devices. I started by giving East-PC an IP address of `10.1.20.2`, a subnet mask of `255.255.255.0` and a default gateway of `10.1.20.1`. 

![image](https://github.com/user-attachments/assets/c081164f-b979-4f46-8324-7c056b40cc13)

I then gave West-PC an IP address of `10.1.40.2`, a subnet mask of `255.255.255.0` and a default gateway of `10.1.40.1`.

![image](https://github.com/user-attachments/assets/04d35758-8fcb-4760-bfac-796056af0662)


### Configure OSPF on routers

Border-Router1
```
enable
conf t
router ospf 1
network 10.1.1.0 0.0.0.7 area 0
exit
exit
copy run start
```

DataCenter-Router3
```
enable
conf t
router ospf 1
network 10.1.1.0 0.0.0.7 area 0
network 10.1.1.20 0.0.0.3 area 0
network 10.1.1.32 0.0.0.3 area 0
exit
exit
copy run start

```

East-Router2
```
enable
conf t
router ospf 1
network 10.1.1.20 0.0.0.3 area 0
network 10.1.20.0 0.0.0.255 area 0
exit
exit
copy run start
```

West-Router4
```
enable
conf t
router ospf 1
network 10.1.1.32 0.0.0.3 area 0
network 10.1.40.0 0.0.0.255 area 0
exit
exit
copy run start
```