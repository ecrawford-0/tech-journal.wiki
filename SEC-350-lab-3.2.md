
on fw01, the following commands were to allow wks01 to have outside connectivity


First setup NAT


```
configure 
set nat source rule 15 description "NAT FROM LAN TO WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```

![nat-rule](https://user-images.githubusercontent.com/61421800/151842475-8cc7b053-959c-445d-aa0b-5f77a3e8f0b2.PNG)



Then add the corresponding LAN IPs for dns forwarding
```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```

![dns-service](https://user-images.githubusercontent.com/61421800/151842703-2648338e-7c4b-4813-83ff-86d33c394daf.PNG)


Then wks01 can have outside connectivity

![deliverable1](https://user-images.githubusercontent.com/61421800/151842115-12521318-c1d1-441a-890e-43e38aafefe5.PNG)


![deliverable2](https://user-images.githubusercontent.com/61421800/151842114-a71e1926-4554-4f00-ac28-000fe722f1f2.PNG)


## Setup fw01-mgmt

![fw-mgmt-interfaces](https://user-images.githubusercontent.com/61421800/151843097-4c09e49f-c568-4865-a2ba-48259e4f2107.PNG)

then setup hostname
```
configure
set system hostn-name fw-mgmt-emily
commit
save
```

Setup interfaces
```
configure
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28

set interfaces ethernet eth0 description "EMILY-LAN"
set interfaces ethernet eth1 description "EMILY-MGMT"
```
Then set static route
```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
```
