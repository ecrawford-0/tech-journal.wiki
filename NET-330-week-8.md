
Lab 8-1 

```
no router ospf 1 
```
Troubleshooting 

set vlan 10 to wrong ip on the multilayer switch, then set it to the correct one (172.16.10.2)

```
vlan 10
ip address 172.16.10.2 255.255.255.0
```


Lab 8-2

on btv router 
```
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
default-information originate
exit
router bgp 1
redistribute ospf 1
```

