need to cover the following 

- Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
- Commands to create VLANS on switch
- Setting access and trunk ports on switch
- Configure interfaces in "ranges"


In this lab, I setup a network including different machines on different vlans. The vlans spanned over 4 edge switches. Finally I enabled routing on the East-Core and West-Core Switches. Below is a screenshot of the entire network.

![network-overview-week-2](https://user-images.githubusercontent.com/61421800/132265140-4a89a41f-6cf4-4242-af89-76deee6bc9a0.PNG)

VLAN Network Table
| **VLAN Number** | **VLAN NAME** | **Network** | **Netmask** | **Router Address** | 
| -----| --------- | ------- | ------- | -------------- | 
| 100  | FacStaff  | 10.11.10.0/24 | 255.255.255.0   | 10.11.10.1               |
| 110  | Student   | 10.11.8.0/23       | 255.255.254.0        | 10.11.8.1                |
| 130  | lab1      | 10.11.12.0/26        | 255.255.255.192        | 10.11.12.1               |
| 140  | lab2      | 10.11.12.64/26        | 255.255.255.192        |  10.11.12.65              |

Host Network info 
|     name    | ip address | 
| ----------  | ---------- | 
| FacStaff-01 | 10.11.11.2 | 
| FacStaff-02 | 10.11.11.3 | 
| FacStaff-03 | 10.11.11.4 | 
| FacStaff-04 | 10.11.11.5 | 
| FacStaff-05 | 10.11.11.6 | 
| FacStaff-06 | 10.11.11.7 | 
| Student-01  | 10.11.8.2  | 
| Student-02  | 10.11.8.3  | 
| Student-03  | 10.11.8.4  | 
| Student-04  | 10.11.8.5  | 
| Student-05  | 10.11.8.6  | 
| Student-06  | 10.11.8.7  | 
| Lab1-01     | 10.11.12.2 | 
| Lab1-02     | 10.11.12.3 | 
| Lab2-01     | 10.11.12.66 |

## Enabling routing 
go on the Core Switches

```
enable
config
```

```
ip routing
```

```
interface vlan 100 
ip address 10.11.10.1 255.255.255.0
```
![enable-routing-core-vlan-100](https://user-images.githubusercontent.com/61421800/132266366-f08c120f-9d4a-488f-a755-b97dfe51eef8.PNG)



## Troubleshooting 

When doing a test to make sure that hosts on the same vlan on the same switch. FacStaff-03 could not ping FacStaff-04. Although FacStaff-04 could ping FacStaff03. I double checked that the vlan database on East-Edge-02 was correct as well as that FastEthernet0/4 - FastEthernet0/12 were set to vlan 100. I next checked to make sure that ip addresses of both machines were correct. Nothing seemed to work. The only solution was deleting FacStaff-03 and setting the ip address, subnet mask, and default gateway again and then everything worked. 