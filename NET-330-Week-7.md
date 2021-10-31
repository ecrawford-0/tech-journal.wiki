## Introduction 
For this week OSPF was setup in the packet tracer environment for lab 7-1. Below is a screenshot of the network

![Network overview](https://user-images.githubusercontent.com/61421800/137763750-c3693acb-1de5-46be-be1e-7b843b6dc0c0.PNG)

- [Setting Interfaces](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-7#setting-interfaces)
- [Configuring OSPF](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-7#configure-ospf)


## Setting interfaces 
First like always all the IPs were set for Routers and end devices. Do this either command line or the config tab. Also make sure the interfaces are turned on as well or use `no shutdown` command.

For East-Router 2 it is connected to the East Network and East to Data center network 
```
interface GigabitEthernet 0/0
ip address
ip address 10.11.1.21 255.255.255.252
exit 

interface GigabitEthernet 0/1
ip address 10.11.20.1 255.255.255.252
exit 
```

Then for DataCenter-Router3 it is connected to 3 networks. the East to DataCenter, Border to DataCenter, and DataCenter to west, and needs 3 addresses for each interface. 

```
interface GigabitEthernet 0/0
ip address 10.11.1.22 255.255.255.252
exit 

interface GigabitEthernet 0/1
ip address 10.11.1.33 255.255.255.252
exit

interface GigabitEthernet 0/2
ip address 10.11.1.2 255.255.255.248
```

The West-Router4 is connected to the DataCenter to West network and West network.
```
interface GigabitEthernet 0/0
ip address 10.11.1.34 255.255.255.252
exit 

interface GigabitEthernet 0/1
ip address 10.11.40.1 255.255.255.0
exit
```

Finally the Border Router is connected to the Border to Datacenter network and only 1 interface was set.
```
interface GigabitEthernet 0/0
ip address 10.11.1.1 255.255.255.248
exit 
```

## Configure OSPF

when configuring OSPF it follows the general command syntax. For the second command repeat this for as many networks are connected to the particular router.
```
router ospf 1
network [the network address of a network this router is connected to [wild card subnet mask] area 0  
```

For East-Router2 it is connected to two networks, first east network is configured then the east to 

```
router ospf 1
network 10.11.20.0 0.0.0.255 area 0
network 10.11.1.20 0.0.0.3 area 0
```

On DataCenter-Router 3 since it is connected to 3 networks it needs 3  
```
router ospf 1 
network 10.11.1.20 0.0.0.3 area 0
network 10.11.1.32 0.0.0.3 area 0
network 10.11.1.0 0.0.3.255 area 0
```

On Border-Router1
```
router ospf 1
network 10.11.1.0 0.0.3.255 area 0
```

On West Router
```
router ospf 1
network 10.11.1.32 0.0.3.255 area 0
network 10.11.40.0 0.0.0.255 area 0
```

![datacenter-router3](https://user-images.githubusercontent.com/61421800/137763542-333e037f-4fa6-4b0e-ab84-eb7e394bbc5a.PNG)


Finally East-PC and West-PC can ping each other

![west-to-east](https://user-images.githubusercontent.com/61421800/137771076-5e62115f-3274-4405-83e6-bad800d313f9.PNG)
![east-to-west](https://user-images.githubusercontent.com/61421800/137771082-7d86da6c-fb0c-4646-b164-3c74e89f3362.PNG)


