## Introduction 

For this week RIP was setup on `fw01` and `fw-mgmt`. Then the firewall walls were enabled and had everything whitelisted and then only the necessary traffic through. Below is a screenshot of the current network map.


![SEC350-week4 table drawio (3)](https://user-images.githubusercontent.com/61421800/153728094-987d4ed8-6b48-440e-be14-fba438f68755.png)


### Sections 
- [Setup RIP](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#setting-up-rip)
- [Updating Vyos](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#updating-vyos)
- [Creating Firewall Zones](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#creating-firewall-zones)
- [Creating Firewall Rules](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#creating-firewall-rules)
- [Debugging Firewall Rules](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#debugging-firewall-rules)
- [Exporting Vyos Configuration](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#exporting-vyos-configuration)
- [Reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-4#reflections)

## Setting up RIP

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

Below is the screenshots of the config for `fw01` and `fw-mgmt`

![fw-protocols](https://user-images.githubusercontent.com/61421800/153776461-f3fb30b9-1aed-4ac8-8a5a-ef42fdfbc598.jpg)

![fw-mgmt-protocols](https://user-images.githubusercontent.com/61421800/153776466-ff4cec8f-0135-442e-b004-98d2fd9bc234.jpg)


Next delete NAT from mgmt to LAN on fw-mgmt as this decreases visibility within the network. 

```
delete nat source rule 10
commit
save
```
![4 1-deliverable-2b](https://user-images.githubusercontent.com/61421800/153776360-f892bb44-f90c-403d-8460-22a55279e370.jpg)


Finally on fw tweak the NAT rule slightly with the following commands  

```
set nat source rule 20 description "NAT FROM MGMT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
```
![fw-rule-20](https://user-images.githubusercontent.com/61421800/153776702-a746042f-6158-4b19-8720-9c56edd4d252.jpg)

## Updating Vyos

Both of the vyos machines are running firmware that has issues, so both were updated with the following commands 

```
system add image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
reboot
```

## Creating Firewall Zones

When creating the different firewall zones there will need to be two for every interface as there is the inbound and outbound traffic to handle. 

Below are the commands used to setup all the firewall zones on fw01
```
set zone-policy WAN interface eth0
set zone-policy DMZ interface eth1
set zone-policy LAN interface eth2

```

Below are the commands used to set the fw-mgmt firewall zones 
```
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
```

## Creating Firewall Rules 

Next all the firewall rules are created by default everything will be dropped and logged, and exceptions are added to allow traffic through the firewall. 

Below are commands used to drop all connection and enable logging on `fw01`

```
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-logging

set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-logging

set firewall name LAN-TO-WAN default-action drop
set firewall name LAN-TO-WAN enable-default-log

set firewall name WAN-TO-LAN default-action drop
set firewall name WAN-TO-LAN enable-default-log

set firewall name LAN-TO-DMZ default-action drop
set firewall name LAN-TO-DMZ enable-default-log

set firewall name DMZ-TO-LAN default-action drop
set firewall name DMZ-TO-LAN enable-default-log
```

Next are the commands to drop/log for `fw-mgmt`
```
set firewall name LAN-TO-MGMT default-action drop
set firewall name LAN-TO-MGMT enable-default-log

set firewall name MGMT-TO-LAN default-action drop
set firewall name MGMT-TO-LAN enable-default-log
```
The next step is to allow all the exceptions through 

### WAN-to-DMZ Rules

WAN-to-DMZ Allow http traffic from WAN to DMZ on fw1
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

### DMZ-to-WAN
Allow authorized connections from DMZ-to-WAN on fw1
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable 
commit
save
```

### DMZ-to-LAN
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

Allow established connections from DMZ-TO-LAN
```
configure
set firewall name DMZ-TO-LAN rule 1 action accept
set firewall name DMZ-TO-LAN rule 1 state established enable 
commit
save
```

### LAN-TO-DMZ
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


### LAN-TO-WAN rules

Allow everything from the LAN to WAN through
```
configure
set zone-policy zone WAN from LAN firewall name LAN-TO-WAN
set firewall name LAN-TO-WAN rule 1 action accept
commit
save
```

### WAN-TO-LAN
```
configure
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

###  LAN-TO-MGMT 

Allow any established connections through
```
set firewall name LAN-TO-MGMT rule 1 action accept
set firewall name LAN-TO-MGMT rule 1 state established enable
set firewall name LAN-TO-MGMT rule 1 description "allow established connections through"
commit 
save
```

Allow logs from LAN to log01
```
set firewall name LAN-TO-MGMT rule 15 action accept
set firewall name LAN-TO-MGMT rule 15 destination address 172.16.200.10
set firewall name LAN-TO-MGMT rule 15 protocol udp
set firewall name LAN-TO-MGMT rule 15 destination port 1514
commit
save
```
Allow ICMP to log01 from LAN
```
set firewall name LAN-TO-MGMT rule 20 action accept
set firewall name LAN-TO-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-TO-MGMT rule 20 protocol icmp
commit
save
```

### MGMT-TO-LAN
This allows mgmt to initiate any connection

```
set firewall name MGMT-TO-LAN rule 1 action accept
commit
save
```

## Debugging Firewall Rules

For debugging the firewall it is important that logging is enabled. Below is the general syntax to turn logging on for a given firewall rule

```
set firewall name [firewall-name-goes-here] enable-default-log
```
For testing out with the DMZ and LAN traffic, when sending a test message to `log01` from `web01`, it will fail and below is what is in the `/var/log/messages` on `fw01`


![deliverable-4](https://user-images.githubusercontent.com/61421800/153777595-889c94d7-1767-47a4-8a52-e67585ab4aa8.jpg)

As shown in the screenshot some important information needed are the protocol used, destination port, and destination address. This information is used for created the firewall rule to allow the traffic. 

![image](https://user-images.githubusercontent.com/61421800/153777816-f4e7926c-a8a8-4496-9584-e31acb4299ca.png)


Finally the log message will be sent to log01 and is visible in graylog.

![deliverable-5](https://user-images.githubusercontent.com/61421800/153777596-63ce3f58-f6b7-4ea2-829d-e20a68ec09aa.jpg)


## Exporting vyos configuration 

For exporting all the current configuration for vyos I sent the output of the `show configuration` command to a text file, then used scp to move it to rw01 where it was uploaded to github


For fw01 the following commands were used
```
show configuration > fw-01-config.txt
scp fw-01-config.txt emily-crawford@10.0.17.13
```

![move-config-file-fw](https://user-images.githubusercontent.com/61421800/153777885-02bb6f0b-c0fa-4f4d-8961-753de2c0a901.jpg)

Then for fw-mgmt the following commands were used
```
show configuration > fw-mgmt.txt
scp fw-mgmt.txt emily-crawford@10.0.17.13
```
![move-config-file-fw-mgmt](https://user-images.githubusercontent.com/61421800/153777882-cadf57ab-0a0a-477b-8f7b-c63ccffa5684.jpg)

Finally on rw01 the files were successfully moved over

![files-moved](https://user-images.githubusercontent.com/61421800/153778042-7eeec887-1bba-4eab-8d94-18f6d43651f1.jpg)

Here are links to the [fw01](journal/blob/master/SEC350/vyos-config/fw-01-config.txt) and the [fw-mgmt-configurations](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/vyos-config/fw-mgmt.txt)

## Reflections

I think for this lab the hardest part was keeping track of all the firewall rules and knowing where the traffic was actually going. After I made the network map of the current machines it was much easier to debug issues I was having. Another thing that got me was making sure I saved and commit all the changes. I thought I finished the first lab, but then I realized some things were off and when I checked I realized I didn't commit the changes, but I was already half way through the next lab. So I had to basically finish the second lab before fixing the first one. Although once I realized how/what all the firewalls did it was easier to figure everything out.



