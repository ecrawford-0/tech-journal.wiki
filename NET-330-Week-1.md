## Introduction
In this lab, I setup a network including different machines on different vlans. The vlans spanned over 4 edge switches. Finally I enabled routing on the East-Core and West-Core Switches. Below is a screenshot of the entire network.

![network-overview-week-2](https://user-images.githubusercontent.com/61421800/132265140-4a89a41f-6cf4-4242-af89-76deee6bc9a0.PNG)

Table of Contents
- [Tables of Network information](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#network-information)
- [adding a vlan to the vlan database](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#adding-vlan-to-vlan-database)
- [configuring several port interfaces on switch](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#configuring-several-port-interfaces-on-switch)
- [Enabling routing](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#enabling-routing)
- [Different Cisco Switch & Router Modes](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#different-cisco-switch--router-modes)
- [Troubleshooting](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-1/#troubleshooting)

## Network information 
VLAN Network Table
| **VLAN Number** | **VLAN NAME** | **Network** | **Netmask** | **Router Address** | 
| -----| --------- | ------- | ------- | -------------- | 
| 100  | FacStaff  | 10.11.10.0/24 | 255.255.255.0   | 10.11.11.1               |
| 110  | Student   | 10.11.8.0/23       | 255.255.254.0        | 10.11.8.1                |
| 130  | lab1      | 10.11.12.0/26        | 255.255.255.192        | 10.11.12.1               |
| 140  | lab2      | 10.11.12.64/26        | 255.255.255.192        |  10.11.12.65              |

Host Network info 
|     name    | ip address | Subnet Mask     |   Default Gateway  |
| ----------  | ---------- | --------------- |  ----------------- |
| FacStaff-01 | 10.11.11.2 | 255.255.255.0   | 10.11.11.1         |
| FacStaff-02 | 10.11.11.3 | 255.255.255.0   | 10.11.11.1         |
| FacStaff-03 | 10.11.11.4 | 255.255.255.0   | 10.11.11.1         |
| FacStaff-04 | 10.11.11.5 | 255.255.255.0   | 10.11.11.1         |
| FacStaff-05 | 10.11.11.6 | 255.255.255.0   | 10.11.11.1         |
| FacStaff-06 | 10.11.11.7 | 255.255.255.0   | 10.11.11.1         |
| Student-01  | 10.11.8.2  | 255.255.254.0   | 10.11.8.1          |
| Student-02  | 10.11.8.3  | 255.255.254.0   | 10.11.8.1          |
| Student-03  | 10.11.8.4  | 255.255.254.0   | 10.11.8.1          |
| Student-04  | 10.11.8.5  | 255.255.254.0   | 10.11.8.1          |
| Student-05  | 10.11.8.6  | 255.255.254.0   | 10.11.8.1          |
| Student-06  | 10.11.8.7  | 255.255.254.0   | 10.11.8.1          |
| Lab1-01     | 10.11.12.2 | 255.255.255.192 | 10.11.12.1         |
| Lab1-02     | 10.11.12.3 | 255.255.255.192 | 10.11.12.1         |
| Lab2-01     | 10.11.12.66 |255.255.255.192 | 10.11.12.65        |

## Adding vlan to vlan database
First go to the switch to be configured, then enter privileged EXEC mode with the command 
```
enable
```
Next configure the vlan database with the command 
```
vlan database
```
To enter add a vlan name and number use the following syntax
``` 
vlan [enter vlan number] name [enter name of vlan]
```
To add the FacStaff vlan 100 I used the following command
```
vlan 100 name FacStaff
```
![vlan-databse](https://user-images.githubusercontent.com/61421800/132960883-711cc40d-d1e9-425f-8ae9-9857bdb44356.PNG)


## Configuring several port interfaces on switch
First go to the switch to be configured, then enter global configuration mode with the following commands
```
enable
config terminal
```

Next to configure different vlans for different ports use the following commands

```
interface range FastEthernet 0/[beginning-[end]
switchport [will be either access or trunk] vlan [vlan number]
```

For configuring it so the FacStaff vlan (100) would use ports 4-12 I used the following commands
```
interface range FastEthernet 0/4-12
switchport access vlan 100
```
![vlan config](https://user-images.githubusercontent.com/61421800/132959735-12b59c30-1f69-4c48-8473-6a6f86554ca7.PNG)

## Enabling routing 
go on the Core Switches enter global configuration mode with the following commands.

```
enable
config
```
Then enable routing for the switch with the following command.
```
ip routing
```
After the ip addresses for the vlan can be set use the following syntax below 
```
interface vlan [enter vlan number] 
ip address [default gateway ip address] [subnet mask]
```
To configure the FacStaff vlan which is vlan 100 I used the following commands

```
interface vlan [enter vlan number] 
ip address 10.11.10.1 255.255.255.0
```
![routing](https://user-images.githubusercontent.com/61421800/132960948-876495a3-a8d1-40bb-b880-2ca3bb6f970b.PNG)

## Different Cisco Switch & Router Modes
On the Cisco Switch and Router there are several different modes or levels. Below is a description of some of the more common modes when executing commands.

**User EXEC:** This is the most basic mode, to enter this mode simply press `enter`. While in this mode it is possible to change terminal settings, perform some basic tests, and display system info. While in this mode the prompt is a `>` sign. See the below screenshot of how to enter this mode and what it looks like

![exec-mode](https://user-images.githubusercontent.com/61421800/132961664-3b244cdf-65ec-489f-b563-22c77d09cc7e.PNG)

**Privileged EXEC:** This mode has more privilege and is like the sudo or administrative access. In this mode it is possible to configure router operating parameters, it is also recommended to add a password to prevent unauthorized access. To enter this mode type `enable` while in user exec mode. While in this mode the prompt is a `#` sign. See the below screenshot of how to enter this mode and what it looks like 

![privileged-exec](https://user-images.githubusercontent.com/61421800/132961663-c058d47e-7190-447a-9876-a26e756ebd28.PNG)

**Global config:** This device has even more power than privileged exec mode. While in this mode it is possible to configure device-wide settings, configure interfaces, configure the router/switch, and do line configuration. To enter this mode type `config terminal` while being in privileged exec mode. While in this mode the prompt is `(config)#`.See the below screenshot of how to enter this mode and what it looks like 


![global-configuration](https://user-images.githubusercontent.com/61421800/132961662-79d8a425-f96b-4f0b-8d99-bb69d13ee009.PNG)

**Interface config:**Interface config mod is used to configure certain interface settings such as the different Ethernet ports. To enter this mode it depends on the interface being configured, but it follows the syntax of `interface [name of interface to be configured]` while being in global config mode. See the below screenshot of how to enter this mode and what it looks like 


![interface-configuration-mode](https://user-images.githubusercontent.com/61421800/132961665-2b60b591-4725-4325-a762-11dee10ac9e2.PNG)
## Troubleshooting 

When doing a test to make sure that hosts on the same vlan on the same switch. FacStaff-03 could not ping FacStaff-04. Although FacStaff-04 could ping FacStaff03. I double checked that the vlan database on East-Edge-02 was correct as well as that FastEthernet0/4 - FastEthernet0/12 were set to vlan 100. I next checked to make sure that ip addresses of both machines were correct. Nothing seemed to work. The only solution was deleting FacStaff-03 and setting the ip address, subnet mask, and default gateway again and then everything worked. 