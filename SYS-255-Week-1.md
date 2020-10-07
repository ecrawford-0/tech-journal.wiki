# Overview:
This was the first week and its main focus was on introduction and setting up our virtual environment for labs to be completed. This environment is known as [vSphere](https://www.vmware.com/products/vsphere.html)

## Lab notes:
In the lab I configured 2 machines, wks01 and fw01. wks01 is the client machine and is its operating system is Windows 10. fw01 is the firewall and its operating system is FreeBSD. I configured the WAN and LAN interfaces to be "connected" fw01 and wks01. Then I assigned ip addresses to both the WAN and LAN. Then finally pfsense was configured using the System Wizard to allow for wks01 to connect to the internet.

**Virtual Machine Interface Configuration**
| Virtual machine name  | Network Adapter 1 |   Network Adapter 2 |  IP address | DNS server address | 
| --------------------  | ----------------- | ------------------  | ----------- | -----------------  |
|      wks01             |   LAN                | N/A                    | 10.05.100   | 10.0.5.2           |
|      fw01             |   WAN             |      LAN            |  n/a        | n/a                |
## 

**WAN and LAN Configuration**
|        | assigned interfaces |  configure with DHCP?  | Ip address      | Subnet Mask  | Upstream LAN gateway? | enable IPv6 configuration? | enable LAN DHCP Server?| revert to HTTP?| 
| ------ | -----------------   | ---------------------- | --------------- | ------------ | --------------------  |------------------------ | ----| ---|
|  WAN   |  em0                |  no                    |  10.0.17.106/24 |  24          |  10.0.17.2            |no                       | no  | no |
|  LAN   |  em1                |  no                    |  10.0.5.2/24    |  24          |       n/a             |no                        |  no| no |
## 

**fw01 gui configuration** 
| Hostname        | Domain              | Primary DNS | block private networksfrom entering via WAN? | 
| --------------  | ------------------  | ----------- | -------|
| f1-emilycrawford| emilycrawford.local |   8.8.8.8   | no |
 
## Interesting tech terms and more:
**Pfsense:**
pfsense is a open source operating system for routers and firewalls. pfsense offers an alternative to the commercial hardware firewalls compared to pfsense wchich is software based. [_General Information — Comparison_](https://docs.netgate.com/pfsense/en/latest/general/comparison-to-commercial-alternatives.html). pfsense was designed to be flexible allowing it be deployed on any network size, from home network to entire large corporation. The advantage to using pfsense is because it is open source it is constantly being updated and patched regularly. Compared to the average "off-the-shelf-router" which has less functionality and could possibly have vulnerabilities which might not be patched in a timely manor. [_What Is PfSense_](https://teklager.se/en/pfsense-introduction-open-source-router-firewall/)  



**WAN:**
Stands for Wide Area Network and is a collection of LANs or local area networks. There are WAN routers which are the border between two different WANs and have specific WAN protocols such as Packet over SONET/SDH(PoS). Software was created to make WAN architectures easier to deploy, operate, and manage.["What Is a WAN?"](https://www.cisco.com/c/en/us/products/switches/what-is-a-wan-wide-area-network.html)

**Upstream Gateway:**
The upstream gateway is the gateway for the default gateway. When setting up a default gateway there are other gateways which have differing priorities ranging from 0-255. When a gateway is marked as the upstream gateway it is given higher priority, although several gateways can receive the upstream gateway flag.    
[_Gateways— OPNsense Documentation_](https://docs.opnsense.org/manual/gateways.html)

***
Sources:

_Gateways— OPNsense Documentation_. https://docs.opnsense.org/manual/gateways.html. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Accessed 10 Sept. 2020.

_General Information — Comparison to Commercial Alternatives | PfSense Documentation_. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://docs.netgate.com/pfsense/en/latest/general/comparison-to-commercial-alternatives.html. Accessed 10 Sept. 2020.

“What Is a WAN? Wide-Area Network.” _Cisco_, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.cisco.com/c/en/us/products/switches/what-is-a-wan-wide-area-network.html.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Accessed 10 Sept. 2020.

_What Is PfSense - Introduction to Open Source Router/Firewall Operating System_. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://teklager.se/en/pfsense-introduction-open-source-router-firewall/. Accessed 10 Sept. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020.

***
<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-2"> next ➡️  </a>
</p>
