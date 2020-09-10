# Overview:
This was the first week and its main focus was on introduction and setting up our virtual environment for labs to be completed. This environment is known as [vSphere](https://www.vmware.com/products/vsphere.html)

## Lab notes:
In the lab I configured 2 machines, wks01 and fw01. wks01 is the client machine and is its operating system is Windows 10. fw01 is the firewall and its operating system is FreeBSD. I configured the WAN and LAN interfaces to be "connected" fw01 and wks01. Then I assigned ip addresses to both the WAN and LAN. Then finally pfsense was configured using the System Wizard to allow for wks01 to connect to the internet.

**Virtual Machine Interface Configuration**
| Virtual machine name  | Network Adapter 1 |   Network Adapter 2 | 
| --------------------  | ----------------- | ------------------  |
|      wk01             |                   |                     |
|      fw01             |   WAN             |      LAN            |
## 

**WAN and LAN Configuration**
|        | assigned interfaces |  configured with DHCP? | Ip address      | Subnet Mask  | Upstream LAN gateway? | 
| ------ | -----------------   | ---------------------- | --------------- | ------------ | --------------------  |
|  WAN   |  em0                |  no                    |  10.0.17.106/24 |  24          |  10.0.17.2            |
|  LAN   |  em1                |  no                    |  10.0.5.2/24    |  24          |       n/a             |
## 

 
## Interesting tech terms and more:
pfsense: 
WAN:


 