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

```
enable
conf t
ipv6 general-prefix midd-pre 2001:1890:139D::/64
interface fastethernet0/1
ipv6 address midd-pre ::1/64
no shutdown
exit
ipv6 unicast-routing
```

```
enable
conf t
ipv6 unicast-routing

```