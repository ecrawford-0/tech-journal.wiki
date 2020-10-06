
# Overview:
This week dealt with more stuff with ADDS and creating group policies and preparing for the midterm assessment.

##  Plan for rebuilding environment

### Part 1. Cabling, Firewall, and Workstation1 
1. cable all devices so that they are on they are connected to the appropriate WAN/LAN. 

| device name | purpose | Network adapter 1 | Network adapter 2 |
| ------------| --------| ----------------- | ----------------- |
| ad01        | provide domain name, run active directory, control/enforce group policies| LAN | N/A |
| dhcp01      | dhcp server to automatically assign ip addresses | LAN | N/A |
| fw01      | firewall to separate local network from the WAN, uses pfsense | WAN | LAN |
| wks01      | end user computer | LAN | N/A  |

2. set interface ip address, set the WAN to be the first interface which is em0 and set the LAN to be set as the second interface which is em1. This is because the WAN is "cabled" to the first network adapter in vcenter.

| name  | interface | don't configure with... | ip address |  subnet mask                       | upstream gateway |
| ----- | --------- | ----------------------  | -----------| ----------------------------------- | ------------------| 
| WAN   |   em0     |dhcp, ipv6, http gui| 10.0.17.106 unless given new WAN address| 24, unless given new subnet mask | same as ip address|
| LAN   |   em1     |dhcp, ipv6, LAN dhcp server | given firewall ip address | 24, unless given new subnet mask| none |

 3. Next sign into wks01 with Champ account/other default account and type `lusrmgr.msc` under users create new user and password, then add to Administrator group.
4. login as local admin account and temporarily set static ip.  Go to control panel -> network and internet -> network and sharing center -> ethernet0 -> properties -> Internet Protocol Version 4 (TCP/IPv4) -> properties 

| ip address | subnet mask | default gateway | DNS server |
| ---------- | ------------| ----------------| ---------- |
| given wks01 ip address | given subnet mask | firewall ip | firewall ip | 

5. Next open browser and enter ip address of firewall, it should bring up the pfsense login screen. Login with default credentials as admin.
6. Follow system wizard

| hostname | domain | primary dns server | override DNS | Block RFC1918 Private Networks | Block bogon networks |
| --------| --------| ------------------| -------------| --------------------------- | --------------------|
| fw1-emily| emily.local| 8.8.8.8| no| no | yes|
7. set root password to something other than the default password
8. At this point wks01 should be able to access the internet.


### Set up DHCP and ADDs
1. on ad01 first make sure it can ping outside network
2. promote ad01


# Configurations, accounts, and more currently set in environment 
default account for wks01: Champ

default pfsense account: admin *note this will be changed to something else after Part 1 step 7

| account name | which workstation is it for | description |
| ------------ | --------------------------- | ----------- |
| Champ        | wks01                       | a default account to get into wks01 |
| emily-loc    | wks01                       | a local account for wks01 with administrative privileges |




