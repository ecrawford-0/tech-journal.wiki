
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


## Lab 4.2

update vyos 

```
system add image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
reboot
```


Allow http traffic from WAN to DMZ on fw1
```
configure
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
commit save
```

Allow ssh connection from WAN (rw01) to DMZ on fw1
```
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 protocol tcp
set firewall name WAN-to-DMZ rule 20 description "Allow WAN Access to Web01 via SSH"
set firewall name WAN-to-DMZ rule 20 source address 10.0.17.13
```

Allow authorized connections from DMZ-to-WAN on fw1
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable 
commit
save
```

Allow logging from DMZ-to-LAN on fw1
```
configure
set firewall name DMZ-TO-LAN rule 10 action accept
set firewall name DMZ-TO-LAN rule 10 destination port 1514
set firewall name DMZ-TO-LAN rule 10 protocol udp
set firewall name DMZ-TO-LAN rule 10 description "Allow LAN Access to DMZ"
commit
save
```

Allow LAN-TO-DMZ http
```
configure
set firewall name LAN-TO-DMZ rule 10 action accept
set firewall name LAN-TO-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-TO-DMZ rule 10 destination port 80
set firewall name LAN-TO-DMZ rule 10 protocol tcp
set firewall name LAN-TO-DMZ rule 10 source address 172.16.150.0/24
set firewall name LAN-TO-DMZ rule 10 description "Allow LAN access to web01"
commit
save
```

Allow established connections from DMZ-TO-LAN
```
configure
set firewall name DMZ-TO-LAN rule 1 action accept
set firewall name DMZ-TO-LAN rule 1 state established enable 
commit
save
```

Create firewall from LAN-TO-WAN
```
configure
set firewall name LAN-TO-WAN default-action drop
set firewall name LAN-TO-WAN enable-default-log
set zone-policy zone WAN from LAN firewall name LAN-TO-WAN
commit
save
```

Allow any connection from LAN to WAN
```
set firewall name LAN-TO-WAN rule 1 action accept
commit
save
```

Create the WAN-TO-LAN firewall rule 
```
configure
set firewall name WAN-TO-LAN default-action drop
set firewall name WAN-TO-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-TO-LAN
commit
save
```

Allow all traffic from WAN-TO-LAN
```
set firewall name WAN-TO-LAN rule 1 action accept
commit
save
```
## fw-mgmt 
create the zones
```
set zone-policy zone zone LAN interface eth0
set zone-policy zone zone MGMT interface eth1

```
###  create LAN-TO-MGMT firewall


-- haven't done yet
```
set firewall name LAN-TO-MGMT default-action drop
set firewall name LAN-TO-MGMT enable-default-log
```

### create MGMT-TO-LAN firewall