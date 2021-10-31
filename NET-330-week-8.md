## Introduction 
In Lab 8-2 it builds off the work completed in lab 8-1 and makes it so BGP is enabled allowing every device from each of the networks to communicate with each other.

![net-map](https://user-images.githubusercontent.com/61421800/139567830-705c6191-95ef-4588-9e7e-7714084c80b6.PNG)

- [OSPF and BGP](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-8#ospf-and-bgp)
- [General Command for BGP setup](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-8#general-commands-for-bgp-setup)
- [BGP router config](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-8#bgp-router-config)
- [Troubleshooting and possible fixes](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-8#troubleshooting-and-possible-fixes)

## OSPF and BGP

OSPF was previously setup for the BTV router, but now BGP needs to be set up and the needs to be redistributed. Below are the commands  
```
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
default-information originate
exit
router bgp 3033
redistribute ospf 1
```

After the redistribution the network neighbor is also defined 
```
network neighbor 192.168.2.1 remote-as 1010
```

## General Commands for BGP setup

For all the other routers OSPF is not needed and they all follow the basic command structure. First the bgp interface number is configured. The neighbors of the router are defined, and the networks the router is directly connected to are also defined. For all the routers there was at least two networks directly connected and at least one neighbor. Also not explicitly stated, but the ip addresses for the interfaces on all the routers need to be set and turned on. This can be done with the gui interface.

```
router bgp [AS number]
neighbor [ip address] remote-as [neighbor network AS number]
network [the network address] mask [mask for network]
```

## BGP router config 

Next Vermont ISP was configured

```
router bgp 1010
neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote as 2054

network 192.168.3.0 mask 255.255.255.252
network 192.168.1.2 mask 255.255.255.252
```


Next the Pacific ISP was configured, and since it was connected to 3 other routers it had the most amount of neighbors and networks within the AS. 
```
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132

network 192.168.1.0 mask 255.255.255.252
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
```

Next the Partner company was setup. The internal network of `10.15.6.0` was also defined  
```
router bgp 34908
neighbor 192.168.3.1 remote as 2054

network 10.15.6.0 mask 255.255.255.0
network 192.168.3.0 mask 255.255.255.252
```

Finally the Customer company was setup 
```
router bgp 5132
neighbor 192.168.4.1 remote-as 2054

network 192.168.4.0 mask 255.255.255.252
network 10.200.24.0 mask 255.255.255.0
```
## Troubleshooting and possible fixes


At the end all the routers should be setup, and the speed up button should be pressed a few times to make sure all routers have the most up to date tables. When troubleshooting, if a ping fails for destination unreachable make sure on that specific router that all the direct networks connected to it are defined since that could be a cause. Also checking the routes on the router is helpful. Also when setting up BGP after defining the neighbor if it shows `neighbor [the ip address] Up` this is a good sign to indicate BGP is working. Below are screenshots of all the router's tables

![btv-router](https://user-images.githubusercontent.com/61421800/139568240-3d32912c-25b4-44d2-981d-2ff92bb20d19.PNG)

![vermont-isp](https://user-images.githubusercontent.com/61421800/139568241-e990b4e3-3577-4fab-b68d-7d22012efb0c.PNG)

![pacific-isp](https://user-images.githubusercontent.com/61421800/139568242-99581372-eba2-4984-94c3-2972f7ca36aa.PNG)

![partner-table](https://user-images.githubusercontent.com/61421800/139568391-14b812ea-63a1-4960-99bf-1ddc538c021a.PNG)

![customer-co](https://user-images.githubusercontent.com/61421800/139568392-f0ded9f4-ec88-4023-a91b-c08be0e2a925.PNG)



