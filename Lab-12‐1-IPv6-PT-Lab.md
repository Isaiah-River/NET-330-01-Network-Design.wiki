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
![image](https://github.com/user-attachments/assets/ff29b481-8aff-4ab6-a600-4b58739fc565)

Middlebury College Router
```
enable
conf t
ipv6 general-prefix midd-pre 2620:E4:C000::/64
interface fastethernet0/1
ipv6 address 2001:1890:139D::/64
no shutdown
exit
ipv6 unicast-routing
```

![image](https://github.com/user-attachments/assets/c738a306-7b0f-4ab8-b6dc-204edff62b5f)

