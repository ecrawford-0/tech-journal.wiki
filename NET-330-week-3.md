## Introduction
For this lab dhcp was setup in packet tracer. With DHCP ip addresses do not need to be manually configured for every host and can be useful with a network with many hosts. For DHCP a server pool is configured, then the DHCP relay is configured, finally clients should be able to use DHCP and get ip addresses dynamically. 

![network-overview](https://user-images.githubusercontent.com/61421800/134792240-64dfc07c-2d1e-4239-b7c7-bca6c01e5764.PNG)
Table of contents
- [How to create pools and configure them](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-3/_edit#how-to-create-pools-and-configure-them)
- [working with serverPool](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-3/_edit#working-with-serverpool)
- [assigning ip-helper address](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-3/_edit#assigning-ip-helper-addresses)
- [Testing dhcp](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-week-3/_edit#testing-dhcp)

## How to create pools and configure them
On the dhcp server first go to the service tab and enable DHCP. After enter a suitable pool name that preferably corresponds with the network/vlan name. Next make sure to set the default gateway is set correctly as well. A DNS server can also be defined, but for this lab no DNS servers were utilized. For the starting IP address set them at an easy number such as 20, 50, 75, or 100. Although it is better to set it as a lower number to accommodate more max users. Make sure the subnet mask for the vlan is correct as well.

![dhcp-server-pools](https://user-images.githubusercontent.com/61421800/134792057-2ab3f7e7-b507-495c-879f-f181deecaf3b.PNG)

## Working with serverPool

When just setting up DHCP there is a pool called `serverPool` this is the default server pool for DHCP. This pool can't be removed and can either be ignored or in this case it was used for vlan 1 Management.

![serverpool](https://user-images.githubusercontent.com/61421800/134791790-ae32a47b-08a4-4e48-82a5-ab4471b46999.PNG)

Although it is definitely easier to simply ignore the serverPool and create all the new pools instead, since serverPool's name can't be overridden.  

## Assigning ip helper addresses

By default the DHCP broadcasts are limited by the subnet a device is on.To allow DHCP broadcasts to cross the router the DHCP relay has to be configured. First go the router, then run the following commands

```
interface vlan [enter vlan number]
ip helper-address [enter dhcp server address]
```
![ip-helper](https://user-images.githubusercontent.com/61421800/134792448-724600bd-43ac-496b-82e5-48d657905313.PNG)

 One thing to note is that in the above screenshot that ip helper was used on vlan 120, but this vlan doesn't exist but there was no error message. So be careful that that ip helper is on a working vlan. 

Also make sure that routing is enabled between the different vlans, on the router run the following command.
```
ip routing
```
Then assign the network to each vlan
```
interface vlan [enter vlan number]
ip address [default gateway] [subnet mask]
```
For vlan 1 which is the default vlan to make it so that it doesn't shutdown run the following commands
```
interface vlan 1
no shutdown
```

## Testing DHCP
At this point everything should be ready for clients to stop using the static ip address and instead use ip addresses assigned by DHCP. Go onto the client machines and change it from `static` to DHCP. Within a few moments the ip address and default gateway will be assigned to the machine.  

![client-dhcp-info](https://user-images.githubusercontent.com/61421800/134791954-bb21ee3a-d552-4c2c-af83-eb3204451094.PNG)

The following command can also be used to renew the ip address lease 
```
ipconfig /renew 
```
Since routing was enabled earlier all the machines should also be able to ping each other.

![pinging](https://user-images.githubusercontent.com/61421800/134792907-ccecde5f-1588-447d-9153-88dc5f17437e.PNG)

## Troubleshooting

When setting up the network I didn't see the network note of what to set each of the networks so I set the network up according to lab 2-1. When I did notice the issue I quickly changed the DHCP server pools but I didn't update the dhcp relay agent so clients couldn't actually find the dhcp server. After updating the dhcp relay agent ip address with the `ip helper-address` command the clients were able to receive their ips. 

