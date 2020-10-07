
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
4. change hostname from default to wks01-emily in Settings -> About -> rename this PC
5 login as local admin account and temporarily set static ip.  Go to control panel -> network and internet -> network and sharing center -> ethernet0 -> properties -> Internet Protocol Version 4 (TCP/IPv4) -> properties 

| ip address | subnet mask | default gateway | DNS server |
| ---------- | ------------| ----------------| ---------- |
| given wks01 ip address | given subnet mask | firewall ip | firewall ip | 

6. Next open browser and enter ip address of firewall, it should bring up the pfsense login screen. Login with default credentials as admin.
7. Follow system wizard

| hostname | domain | primary dns server | override DNS | Block RFC1918 Private Networks | Block bogon networks |
| --------| --------| ------------------| -------------| --------------------------- | --------------------|
| fw1-emily| emily.local| 8.8.8.8| no| **no** | yes|
8. set root password to something other than the default password
9. At this point wks01 should be able to access the internet.


## Part 2: Set up DHCP and ADDs
1. on ad01, change network settings under control panel -> network and internet -> network and sharing center -> ethernet0 -> properties -> Internet Protocol Version 4 (TCP/IPv4) -> properties or open Server Manager -> Local Server -> Ethernet0.

| ip address | subnet mask | default gateway | DNS server | discoverable |
| ---------- | ------------| ----------------| ---------- | -------------| 
| given ad01 ip address | given subnet mask | firewall ip | firewall ip | yes|

2. Make sure to rename computer to ad01-emily and reboot computer
3. While ad01 is rebooting start setting up dhcp01 using nmtui to configure the network settings as follows 

| ip address and subnet mask | gateway | dns | search domain | hostname | 
| -------------------------- | ------- | --- | ------------- | -------- |
| given dhcp ip address / subnet mask | firewall ip | ad01 ip | emily.local | dhcp01-emily |
 
4. Restart with command `systemctl restart network` next create a user with admin privileges first create with `useradd emily`, then set the password `passed emily`, finally add user to wheel group`usermod -aG wheel emily` 

5. At this point ad01 should have finally finished rebooting and hostname should have been changed, and there should be external connectivity as well.
6. Install Active Directory Domain Services under Server Manager -> Manage menu -> Server Roles -> Active Directory Domain Services -> Add feature. Restart server option.
7.  After reboot there should be notification and click where it says "Promote this server to a domain controller", next a forest is created called emily.local and a DSRM password is set, again ad01 will reboot 
8. Next create Reverse lookup zone go under Server Manager -> DNS -> right-click -> DNS manager -> Reverse Lookup Zones -> create New Zone -> enter the network address, was 10.0.5 for old setup.
9. Next create A records for ad01, dhcp01, fw01, and wks01 under DNS manager -> ad01-emily.local-> Forward Lookup Zones -> emily.local -> right click -> New Host (A or AAAA)

| name            | ip address | 
| --------------- | ---------  | 
| ad01-emily      | ad01 ip    | 
| wks01-emily     | wks01 ip   |  
| fw01-emily      | fw01 ip    | 
| dhcp01-emily    | dhcp01 ip  |

10. Create two domain accounts: emily.crawford-adm@emily.local and emily.crawford@emily.local go to Server Manager -> AD DS -> right click -> Active Directory Users and Computers -> User folder -> New user, make sure the -adm account is added to domain admins group 
11. Add wks01 to the emily.local domain. Go to control panel -> network and internet -> network and sharing center -> ethernet0 -> properties -> Internet Protocol Version 4 (TCP/IPv4) -> properties change DNS server. Next go to Control Panel -> System and Security -> System -> System properties -> Change -> enter Member of "emily" -> enter emily.crawford-adm and password on prompt -> restart wks01.
12. Wks01 should now be part of the emily.local domain and when signing on use the emily.crawford-adm@emily.local or emily.crawford@emily.local accounts and don't use the emily-loc account.     

| ip address | subnet mask | default gateway | DNS server |
| ---------- | ------------| ----------------| ---------- |
| given wks01 ip address | given subnet mask | firewall ip | ad01 ip | 

## Part 3 install DHCP
1. Go back on dhcp and make sure it can ping the other computer by hostname such as ad01-emily and fw01-emily
2. ssh with either PuTTY or powershell from ad01 to dhcp01 but first disable IE enhanced security in Server Manager -> Local Server -> IE Enhanced Security Configurations -> Administrators -> select `Off`
3. login to user created in Part 2 step 4
4. install dhcp with command `sudo yum install dhcp`, change the config file which is found at `/etc/dhcp/dhcpd.conf` with a text editor such as vi or nano, then save.

| subnet     | netmask | option routers | option subnet-mask | option domain-name | option domain-name-servers| range | 
| ------     | ------- | -------------- | -------------------| -------------------| --------------------------| ----- | 
| network id | given subnet address | firewall ip | given subnet mask, same as netmask| emily.local| ad01 ip| given range | 

5. start dhcp as root with `systemctl start dhcpd` then enable dhcp with `systemctl enable dhcpd` 
7. Allow dhcp requests through the firewall by running `firewall-cmd --add-service-dhcp --permanent`
8. On wks01 use dhcp and get dynamic ip address: Go to control panel -> network and internet -> network and sharing center -> ethernet0 -> properties -> Internet Protocol Version 4 (TCP/IPv4) -> properties -> change to Obtain an IP address automatically and Obtain DNS server address automatically. To test this release the current ip address with `ipconfig /release` and get new ip address with `ipconfig /renew`

## Part 4 create group policies  
1. Create a new Organizational unit called "SYS255" with Organizational units inside for Accounts, Computers and Groups, on ad01 go to Server Manager -> Local Server -> Tools -> Active Directory Users and Computers -> under emily.local -> create new organizational unit.
2. Move wks01 from emily.local\Computers to the new Computers OU
3. Users can be created in the Accounts folder and groups can also be created in the Groups OU and have users from accounts added. 
4. Once users are created and added to groups, a group policy can be created and managed under Server Manager -> Local Server -> Tools -> Group Policy Management.
5. To create a policy for the SYS255 OU: right click OU -> Create a GPO -> Scope -> Security Filtering -> remove "Authenticated User" -> add desired group -> add "Domain Computers". Under Delegation tab -> Advanced -> uncheck "apply group policy" and select "deny" for Domain Computers. 
6. On group policy right click -> Edit -> select desired change, like remove recycle or bin from desktop, or disable last login and click "enable" 
7. wks01 might have to be restarted for policies to go into effect
8. To see current Group policies that are enforced use command `gpresult /r` to see current policies for user and computer

# Configurations, accounts, and more currently set in environment 

Accounts
| account name | which workstation is it for | description |
| ------------ | --------------------------- | ----------- |
| Champ        | wks01                       | a default account to get into wks01 |
| emily-loc    | wks01                       | a local account for wks01 with administrative privileges |
| admin        | wks01                       | This is the account for pfsense, it is used to also login to the pfsense web gui| 
| emily        | dhcp01                      | This is the named account which has administrative privileges as it is part of the wheel group |  
| Administrator/Emily | ad01                 | This account is the admin for ad01 and is the only account for signing onto ad01 | 
| emily.crawford-adm@emily.local| wks01      |  This is the domain admin account for the emily.local domain | 
| emily.crawford@emily.local| wks01      |  This is an unprivilaged account for the emily.local domain | 

DNS manager A records: network id = 10.0.5
| name            | ip address | 
| --------------- | ---------  | 
| ad01-emily      | 10.0.5.5   | 
| wks01-emily     | 10.0.5.100 |
| fw01-emily      | 10.0.5.2   | 
| dhcp01-emily    | 10.0.5.3   |

DHCP config file 
|file location | subnet mask | netmask | option routers | option subnet-mask | option domain-name | option domain-name-servers| range | default-lease time | max-lease time |
|--------------| ----------- | ------- | -------------- | -------------------| -------------------| --------------------------| ----- | --| --|
| /etc/dhcp/dhcpd.conf| 10.0.5.0| 255.255.255.0 | 10.0.5.2 | 255.255.255.0 | emily.local| 10.0.5.5| 10.0.5.100 10.0.5.150 |  3600 | 14400|


***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-4">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-6"> next ➡️  </a>
</p>


