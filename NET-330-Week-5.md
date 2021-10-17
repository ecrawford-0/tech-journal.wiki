## Introduction

In this week's lab the focus was on setting up NAT (Network Address Translation). In Lab 5-1 Static NAT was set up. In Lab 5-2 PAT (Port Address Translation) was setup. Then in Lab 5-3 both static NAT and PAT were set up. 

- [Lab 5-1 Static NAT](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-5#lab-5-1-static-nat)
- [Lab 5-2 PAT](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-5#lab-5-2-nat-pat)
- [Lab 5-3 ](https://github.com/ecrawford-0/tech-journal/wiki/NET-330-Week-5#lab-5-3)


## Lab 5-1 Static NAT
Below is a screenshot of the format of the network.  
![image](https://user-images.githubusercontent.com/61421800/134948567-44ddc76c-3328-48b1-a958-8e1e5f3d7e4f.png)


First the ip/subnet mask needs to be set for the different interfaces below is the syntax used. Notice `no shutdown` this is an important step. 
```
interface [the interface name and number]
ip address [ip address] [subnet]
no shutdown
```

Below are the commands used for configuring R1 was configured. 

```
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown


interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
```

Next the commands below Then On R0 the FastEthernet interface was set, the clockrate and bandwidth as well.
```
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown

interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
```

### Configure routing

Next for both the routers the routes were set so the 30.0.0.0 devices can access the server. This is what the syntax for the command
```
ip route [the destination address or mapped address] [subnet mask] [route to get to the destination address] 
```

Below is the command used for configuring routing for R1.
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

Below is the command used for configuring routing for R0.
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

### Configure Static NAT on Router 1 

Next an "inside" and "outside" is defined on the NAT interface which is R1 for this lab. Below is the syntax for defining the inside and outside of a NAT
```
interface [the interface] [the interface number]
ip nat [either inside/outside]
```

Below are the commands used on R1.
```
interface fastEthernet 0/0
ip nat inside

interface serial 0/0/0
ip nat outside
```

Next to create the static rule use the following syntax
```
ip nat inside source static [the destination address] [the masqueraded ip address for the destination address]
```

Below is the command used on R1
```
ip nat inside source static 10.0.0.2 50.0.0.1
```

![lab5-static-NAT](https://user-images.githubusercontent.com/61421800/134932509-02c35405-b494-48e8-bf71-b4a05d53d3e9.PNG)
## 


### Lab 5-2 NAT PAT

Below is a screenshot of the network layout

![image](https://user-images.githubusercontent.com/61421800/134948626-964b2e11-8435-46e2-87ad-35cb6d1d138a.png)

First the interfaces for router1 were set. The routing was also setup in the following command
```
interface fastethernet0/0
ip address 192.168.0.1 255.255.255.0
no shutdown
exit

interface serial 0/0/0 
ip address 30.0.0.1 255.0.0.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

Then the interface for router 2 was set using the following command

```
interface FastEthernet 0/1 
ip address 30.0.0.2 255.0.0.0
no shutdown
```

Next on router 1 define the "inside" and "outside" of the PAT was defined. 

```
interface fastethernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
```

The screenshot below is what the nat translations should be after configurations

![router1-nat-translations](https://user-images.githubusercontent.com/61421800/134943693-39b32411-4ce4-4b68-bf47-c61a35f0f42d.PNG)

Then on R1 an address pool was created. In the following commands the pool was called `test` and the range was set to a single ip of `30.0.0.120`. The access list defines what internal IPs can use the public IP pool. Notice that subnet is written in "reverse" as well. Finally the last command the access-list 1 is translated to the PAT IP from the ip pool of test. The overload allows for up to 64,000 clients to use the ip address.  

```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
access-list 1 permit 192.168.0.0 0.0.0.255
ip nat inside source list 1 pool test overload
```
At this point PAT should be working and the different PCs should be able to access the server at 20.0.0.2. On Router 1, it shows how the tcp ports are being used to track the connections.

![router1-nat-translations-done](https://user-images.githubusercontent.com/61421800/134944401-89c284d1-4842-4d68-81a2-e5fd8bbd2ea4.PNG)


## Lab 5-3

Below is the network layout.

![lab5-3](https://user-images.githubusercontent.com/61421800/137572115-889a4198-8b52-4864-a71a-bf0609d1c766.PNG)

First the static route was set on the CC border Router
```
ip route 0.0.0.0 0.0.0.0 219.93.144.1
```

Next the inside and outside of NAT was defined on the CC border Router. 
```
interface fastethernet 0/0
ip nat inside
exit
interface fastethernet 0/1
ip nat outside
```

Next the NAT pool was setup and the 2 access lists were set up as well. 
```
ip nat pool Champlain 219.93.144.100 219.93.144.100 netmask 255.255.255.0
access-list 1 permit 192.168.3.0 0.255.255.255
access-list 1 permit 192.168.4.0 0.255.255.255
ip nat inside source list 1 pool Champlain overload
```

setting up static nat so Pub Web SRV can be accessed via the ip address 219.93.144.2
On CC Border Router run the command
```
ip nat inside source static 192.168.7.3 219.93.144.3
```
The BT webserver can then successfully ping the Pub Web SRV

![BT-to-Pub-Web-Server](https://user-images.githubusercontent.com/61421800/135730877-25f7ebe2-c1fe-407d-8f63-9bffa61a982e.PNG)


## Troubleshooting
For lab 5-1 I didn't have any troubles and everything worked immediately. For lab 5-2 I forgot to set the `no shutdown` which caused some issues until I realized my mistake. 

Another oddity was that after setting up PAT the computers couldn't ping the Burlington Telecom Server, but then I pinged the Burlington Router then I was able to ping the Burlington Telecom Server and I didn't change anything. 

![packet-tracer-being-weird](https://user-images.githubusercontent.com/61421800/135729264-8f38835d-243d-4867-bf22-0f7e398bc23e.PNG)
