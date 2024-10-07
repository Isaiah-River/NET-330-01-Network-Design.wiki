Configure Distribution 


```
write erase
do reload

enable
conf t
hostname G3-DR

vlan 300
name G3-Admin
vlan 310
name G3-Staff
exit
int vlan 300
ip address 182.16.30.1 255.255.255.0
no shutdown
int vlan 310
ip address 182.16.31.1 255.255.255.0
no shutdown
exit 
int GigabitEthernet 2/0/1
```

Configure Edge switch

```
enable 
write erase
do reload
```