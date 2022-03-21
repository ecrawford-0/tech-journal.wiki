## Introduction

For this week wireguard was installed on traveler and when connected to the vpn, it can rdp into mgmt. Below is current network map including vpn connection. 

![network-map drawio (1)](https://user-images.githubusercontent.com/61421800/159336671-3834519b-008e-4f4b-999a-3378c2e89836.png)



- [Install and config wireguard client on traveler](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#install-and-config-wireguard-client-on-traveler)
- [Create new firewall rules on edge01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#create-new-firewall-rules)
- [Set VPN zones](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#set-vpn-zones)
- [fw-mgmt](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#fw01-mgmt)
- [Allow RDP on mgmt](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#allow-rdp)
- [RDP traveler ->mgmt-emily](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#rdp-traveler---mgmt-emily)
- [Command to pull configuration that can be used to rebuild the firewall](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-Week-9#rdp-traveler---mgmt-emily)
    - [edge01 configuration commands](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/vyos-config/week9/edge01-configuration-commands.txt)
    - [edge01 all configuration](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/vyos-config/week9/edge01-configuration-all.txt)
    - [fw-mgmt configuration commands](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/vyos-config/week9/fw-mgmt-configurations-commands.txt)
    - [fw-mgmt all configuration](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/vyos-config/week9/fw-mgmt-configuration.txt)
## Install and config wireguard client on traveler 

Wireguard was installed on traveler

![image](https://user-images.githubusercontent.com/61421800/159281528-77067b49-61f6-4f8c-bcb7-eabd055a56c7.png)

Then a new vpn tunnel was created called `mgmt-vpn`.

![image](https://user-images.githubusercontent.com/61421800/159281863-b8fb8618-8e2d-4395-91bf-36b91eefa5f8.png)

Next the public key from traveler was copied over to edg01 by ssh->jump->ssh->edg01 Then the following commands were used 

```
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
```
![image](https://user-images.githubusercontent.com/61421800/159311226-10a7ed30-3c3b-4dd9-bc64-2d47108040a3.png)


For the last command the run command will generate the public/private keypair for edge01, and the public key is copied to traveler.

![image](https://user-images.githubusercontent.com/61421800/159291266-bae73afb-fa84-4911-9eb8-7b0165d28989.png)

The screenshot below shows the configuration on traveler

![image](https://user-images.githubusercontent.com/61421800/159291173-d1a6e660-84f8-49ad-8a2d-74431dbf16af.png)

Then when running and ipconfig it shows the new ip address as well as being able to successfully ping `10.0.17.113`

![image](https://user-images.githubusercontent.com/61421800/159291680-577c06ba-faca-4034-ac63-c0c973b7ea60.png)
 
## Create new firewall rules 

Next two firewall rules were created one for VPN-TO-LAN which allows the `10.0.99.100` address to connect to mgmt01 over tcp/3389. The other simply allows established connection back from the LAN-TO-VPN.



VPN-TO-LAN
```
set firewall name VPN-TO-LAN default-action drop
set firewall name VPN-TO-LAN enable-default-log
set firewall name VPN-TO-LAN rule 10 action accept
set firewall name VPN-TO-LAN rule 10 description "allow 10.0.99.100 -> mgmt01 tcp/3389"
set firewall name VPN-TO-LAN rule 10 destination address 172.16.200.11
set firewall name VPN-TO-LAN rule 10 destination port 3389
set firewall name VPN-TO-LAN rule 10 protocol tcp
set firewall name VPN-TO-LAN rule 10 source address 10.0.99.100

```
![image](https://user-images.githubusercontent.com/61421800/159294119-dc63d64e-f62f-42cc-8c9c-d6c8ae451f15.png)

LAN-TO-VPN

```
set firewall name LAN-TO-VPN default action drop
set firewall name LAN-TO-VPN enable-default-log
set firewall name LAN-TO-VPN rule 1 action accept
set firewall name LAN-TO-VPN rule 1 state established enable
```
![image](https://user-images.githubusercontent.com/61421800/159294802-3fa6b10b-85bc-4429-9680-4ac7a99ad934.png)


## Set VPN zones 

Next the VPNs zones were set to enable the two new firewall rules. A new zone was created, and the LAN zone was added to. 

```
set zone-policy zone VPN from LAN firewall name LAN-TO-VPN
set zone-policy zone VPN interface wg0
```
![image](https://user-images.githubusercontent.com/61421800/159316189-a444efdc-a643-4f1c-850f-03453f4c3130.png)


```
set zone-policy zone LAN from VPN firewall name VPN-TO-LAN
```
 
![image](https://user-images.githubusercontent.com/61421800/159316442-1b181145-328a-4540-9e0a-2d510c1e4bf2.png)


## fw01-mgmt
Next on fw01-mgmt the `LAN-TO-MGMT` rule was edited to allow traveler to connect to mgmt

```
set firewall name LAN-TO-MGMT rule 40 action accept
set firewall name LAN-TO-MGMT rule 40 description "allow 10.0.99.100 -> mgmt01 tcp/3389"
set firewall name LAN-TO-MGMT rule 40 destination address 172.16.200.11
set firewall name LAN-TO-MGMT rule 40 destination port 3389
set firewall name LAN-TO-MGMT rule 40 protocol tcp
set firewall name LAN-TO-MGMT rule 40 source address 10.0.99.100
```

![image](https://user-images.githubusercontent.com/61421800/159321688-7f3be972-ed86-4d7a-9516-39fa1e502ea8.png)

## Allow RDP

Next on mgmt01 to allow other devices to RDP into it, this setting needs to be enabled. One was is to go to the settings while signed in and check the box the option to allow remote desktop

![image](https://user-images.githubusercontent.com/61421800/159326091-f0234229-01cd-4cd2-860e-94b9c4c83f84.png)

Also on server manager it will show that Remote Desktop is enabled

![image](https://user-images.githubusercontent.com/61421800/159326598-e6cb8bb3-25f7-4647-9cd4-e82bbd00bd75.png)

## RDP traveler -> mgmt-emily

At this point everything should be setup to allow traveler to rdp into mgmt when it is connected to the wireguard VPN.

![image](https://user-images.githubusercontent.com/61421800/159327399-c72e0fd1-923a-49f5-9454-645abb06f0db.png)

## command to pull configuration that can be used to rebuild the firewall 
```
show configuration commands | grep -v "ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```
 