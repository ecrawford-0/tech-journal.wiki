## Introduction
In this lab a small enterprise network was designed and created. Below is a screenshot of the network. 

This network has several different vlans and uses dhcp for assigning ip addresses, a dns server, and a basic web server. 

Below is a screenshot of the completed network. 

![network-overview-end](https://user-images.githubusercontent.com/61421800/134785165-779cbea4-bae2-4958-a27e-809c4a8042d8.PNG)

Table of contents 
- [Introduction](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-4#introduction)
- [Network info](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-4/_edit#network-info) 
- [useful commands - covered no shutdown,routing, ip-helper-address, dhcp, dns](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-4#useful-commands-and-information-used-for-lab)
- [Troubleshooting](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-4#troubleshooting)

## Network info 
| Subnet name | Network Address | Subnet mask | Vlan ID | Default Gateway | DHCP pool range | port assignment |
| ------------| --------------- | ----------- | ------- | --------------- | --------------- | --------------- |
|   Default   | 10.11.1.0/24    |255.255.255.0|   1     |  10.11.1.1      |  10.11.1.20 - 10.11.1.170 | FastEthernet0/1-3|
|   Clinic    | 10.11.2.0/23    |255.255.254.0| 100     |  10.11.2.1      |  10.11.2.20 - 10.11.3.65  | FastEthernet0/4-9|
|   Visitor   | 10.11.4.0/23    |255.255.254.0| 110     |  10.11.4.1      |  10.11.4.20 - 10.11.5.65  | FastEthernet0/10-13|
|   Office    | 10.11.6.0/23    |255.255.254.0| 120     |  10.11.6.1      |  10.11.6.20 - 10.11.7.65  | FastEthernet0/14-19|
|   Counseling| 10.11.8.0/24    |255.255.255.0| 130     |  10.11.8.1      |  10.11.8.20 - 10.11.8.170 | FastEthernet0/20-24|

## Useful commands and information used for lab

The following command is used for making sure that a particular vlan doesn't turn off. This is useful for vlan 1 
```
interface vlan 1
no shutdown 
```

Again setting vlan interface for multiple ports. This following command will config the FastEthernet0/4-10 and set it so the vlan 100 will be assigned to these ports.
```
interface config FastEthernet0/4-10
switchport access vlan 100
```


For enabling routing, this only needs to be done on the layer 3 switch or router. If this is done on a layer 2 switch it will cause connectivity issues. After the vlans need to have an network address associated. 

```
ip routing
interface vlan [enter vlan number]
ip address [default gateway] [subnet mask]
```

If the wrong ip address is set for a vlan, and there shouldn't be one then the `no ip address` command can be used. 

```
interface vlan [enter vlan number]
no ip address
```

When configuring the DHCP server make sure that the DHCP server pools are correct and accurate. Also make sure the DHCP service is set on as well. Below is the DHCP server pools. The DNS server was also added as well.

![dhcp-server-pools](https://user-images.githubusercontent.com/61421800/134784506-7ad7c7b9-6165-4788-bb98-09a900d2c391.PNG)

After on the router and maybe switches the ip helper command needs to be set to help the clients find the dhcp server
```
interface vlan [vlan number]
ip helper-address [ip address of dhcp server]
```

To check what vlans are associated with what ip addresses simply hover over the router/switch.

![Screenshot (5)](https://user-images.githubusercontent.com/61421800/134785131-4cfd3449-4ba3-4ac6-ac20-713e35ba085f.png)


After this step in theory dhcp should be all good, but some troubleshooting may be required. See Troubleshooting section for more info. The next configuration is of setting up the dns server. DNS is more simple after DHCP has been configured. Make sure that the DNS service has been turned on then add a name as well as the corresponding ip address then click `Add`. For naming scheme I had it `station.name.com`, see screenshot below.

![dns-records](https://user-images.githubusercontent.com/61421800/134784868-579434e4-d878-438b-b2b1-1e8419486598.PNG)

After I finished configuring the Counseling Edge Switch and added two clients. This was very simple as I click on the North-Wing switch and copied and pasted to be the counseling center. Then I added the pcs and since dhcp was setup the ip addresses were already handled. 

Finally I added basic server connected to the Data-Center-Core that can be browsed to. This was also very simple as all I needed was to add a dns record for the server and set the ip. The screenshot below is of one of the PCs navigating to the webserver. 
![browse-web](https://user-images.githubusercontent.com/61421800/134785014-78ed814e-0f0a-4956-a7a3-48d711ca7783.PNG)

 
## Troubleshooting

DHCP caused issues the machine directly connected to the router or the switch the dhcp server was connected didn't work. Made sure to use the ip-helper command, but it didn't make a difference. I then made sure to add the corresponding vlan interface on all the switches. This seemed to actually fix my issue. So when DHCP is failing here are places to look
1. DHCP pools
2. Routers - make sure vlans have actual networks associated with them
3. dhcp ip helper-address command, sometimes it doesn't work immediately for some reason.   
4. make sure device is connected to correct port


After computers were receiving the ip address I tried to test connectivity between different networks but it didn't seem to work for some reason. The devices could ping machines on the same vlan on different switches. I thought this had to be an issue with the Hospital Router. I looked at the previous lab's dhcp setup and noticed that only the layer 3 switch had ips assigned to the different vlans, not on every single switch. So for all the switches that I just assigned the ips I deleted the ip address record with the command 
```
no ip address 
```  
For checking to see what vlans have an ip address associated with them simply hovering over the switch it will list out all the vlans and any ips associated with them. 
After DHCP was working, DNS was not working. When pinging the DNS server it revealed that it wasn't getting the pings. Then dragged out a completely new server and set a static ip address and gateway and this new server could communicate with the hosts. 


