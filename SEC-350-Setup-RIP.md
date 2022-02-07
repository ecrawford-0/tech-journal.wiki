
First delete the static route on fw01 to fw-mgmt

```
delete protocols static route 172.16.200.0/28
```
Then enable RIP on the eth2 or LAN interface
```
set protocols rip interface 172.16.05.0/29
```

Then on fw-mgmt enable RIP
```
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
```



Deliverable 3
On fw-mgmt change NAT from 172.16.200.0/28

```
set nat source rule 20 description "NAT FROM MGMT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
```


Lab 4.2

update vyos 

```
system add image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
reboot
```