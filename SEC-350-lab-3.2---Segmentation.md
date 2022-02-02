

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

![fw-mgmt-interfaces-static-route](https://user-images.githubusercontent.com/61421800/152227335-7c14aa0e-51c0-4f85-b0f0-48a558fd1080.jpg)

Then set static route
```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
```
![fw-mgmt-static-route](https://user-images.githubusercontent.com/61421800/152227880-21fbbad9-9b54-467c-8ab7-1b4bcb315062.jpg)

Then set name server to fw1
```
set system name-server 172.16.150.2
```

![show-name-server](https://user-images.githubusercontent.com/61421800/152231272-e10bc7ee-7614-4fe8-852c-cbd85f58302a.jpg)

## Moving log01

at the moment log01 is located in the DMZ, but that's not the best place for it so it was moved to the mgmt network instead.

First log01 was connected to the MGMT network on vsphere

![log01-physical-interface](https://user-images.githubusercontent.com/61421800/152229093-98e7cd08-1dc6-456f-adcb-671f7500e736.jpg)

Next the ip of log01 was changed with `nmtui`

![log01-ip-changed](https://user-images.githubusercontent.com/61421800/152227916-36d2e2af-3871-4b90-82d7-8bbf0eb1f6fe.jpg)

Then run the command `sudo systemctl restart network`

![new-ips](https://user-images.githubusercontent.com/61421800/152227939-5c363b4c-a02d-4da9-923a-8025ef44b2e7.jpg)

Then the log messages on web01, fw1, and graylog config were all changed to reflect the new log01 ip address. 

![update-fw1-authpriv](https://user-images.githubusercontent.com/61421800/152228271-0e895abc-77df-4742-9811-90e3bebfbc00.jpg)

![update-graylog-bind_ip](https://user-images.githubusercontent.com/61421800/152228273-35022605-4f95-4f68-aa55-1c3f8fbe900c.jpg)

![web01-change-rsyslog-conf](https://user-images.githubusercontent.com/61421800/152228275-46a479ee-df23-4af9-88cf-1f5e78de002d.jpg)

## fw-mgmt NAT and DNS setup

Now log01 has been moved, but it doesn't have any outside connectivity and can't ping any other addresses. To fix this NAT ad DNS are setup on `fw-mgmt`.

Below are the commands run on `fw-mgmt` for setting up NAT

```
configure
set nat source rule 10 description "NAT MGMT to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
commit 
save
```
![show-name-server](https://user-images.githubusercontent.com/61421800/152231473-09a17f33-5871-4939-8444-a22f1406abeb.jpg)


Below are the commands run on `fw-mgmt` for setting up DNS
```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```

![dns-forwarding](https://user-images.githubusercontent.com/61421800/152231484-e385a36e-ade6-4a1e-b94c-042bcf03839a.jpg)

Now log01 has outside connectivity

![deliverable3](https://user-images.githubusercontent.com/61421800/152231865-506e2ca5-f56e-4390-a3a7-79e519d0896f.jpg)

## Static route to log01

log01 has outside connectivity, but other machine's such as web01 won't be able to ping it because it is part of the mgmt network but the machines don't know how to get there. So on fw01 another static route was added using the following commands

```
config
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
```

![fw-static-route](https://user-images.githubusercontent.com/61421800/152232786-aba09311-31d1-4e90-b50e-de4032b923d1.jpg)

This will allow web01 to ping log01 with its new IP

![deliverable4](https://user-images.githubusercontent.com/61421800/152233579-a79842ee-4454-4c61-8ad6-8582278d8351.jpg)

## Logging 

With the ping successful this also means that the logging should also be in order, a test message was sent from web01


![deliverable5a](https://user-images.githubusercontent.com/61421800/152234429-c58092b2-36e0-4cc6-8a15-82177074f37b.jpg)

Then on wks01, logging into graylog shows the message

![deliverable5b](https://user-images.githubusercontent.com/61421800/152234430-89d59be3-0d20-4ea4-b1d1-1a825115de14.jpg)
 

### mgmt01 setup

First mgmt01 was connected to the MGMT interface

![mgmt01-physical-interfaces](https://user-images.githubusercontent.com/61421800/152235682-aca5508a-2c74-4635-ab68-3a21b0f6d51b.jpg)

A local administrator account was created with `lusrmgr.msc`

![local-admin-added](https://user-images.githubusercontent.com/61421800/152236636-5c395332-c10c-4cc7-a814-cccc353c2cb6.jpg)

Then the IP addresses were set

![mgmt-networking](https://user-images.githubusercontent.com/61421800/152236948-c13f255e-5007-40be-993f-f1434570482c.jpg)
 
The hostname was changed

![rename-pc](https://user-images.githubusercontent.com/61421800/152237416-7dcaecb6-62c4-470d-b44d-d386e3ef38df.jpg)

Everything should be working now

![deliverable6](https://user-images.githubusercontent.com/61421800/152237953-c1e9e8cb-2a3e-4302-a19d-bc6b170a9b8b.jpg)

