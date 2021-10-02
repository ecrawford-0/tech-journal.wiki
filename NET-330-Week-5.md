## Introduction


## Lab 5-1 NAT Configuration 
![image](https://user-images.githubusercontent.com/61421800/134948567-44ddc76c-3328-48b1-a958-8e1e5f3d7e4f.png)





Setting NAT interfaces

On R1
```
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
```


```
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
```


On R0
```
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
```

```
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown

```


### routing 

R1
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

R0
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

### Configure Static NAT on Router 1 

```
interface fastEthernet 0/0
ip nat inside
```
```
interface serial 0/0/0
ip nat outside
```

finally a static rule is set with the following command on R1
```
ip nat inside source static 10.0.0.2 50.0.0.1
```

![lab5-static-NAT](https://user-images.githubusercontent.com/61421800/134932509-02c35405-b494-48e8-bf71-b4a05d53d3e9.PNG)



### lab 5-1 screenshots

![lab5-1-R0-configure-router-interfaces-and-routing](https://user-images.githubusercontent.com/61421800/134933251-896ec3e8-14cb-4c40-ac9b-7e81dbc5bdad.PNG)
![lab5-1-R1-configure-router-interfaces-and-routing](https://user-images.githubusercontent.com/61421800/134933252-a541004e-05e1-474d-9f76-e276c747bd6c.PNG)






### Lab 5-2 NAT configurations

![image](https://user-images.githubusercontent.com/61421800/134948626-964b2e11-8435-46e2-87ad-35cb6d1d138a.png)

To configure the router interface and set the routing up

on router 1:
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

Then configure the interfaces on router 2
```
interface FastEthernet 0/1 
ip address 30.0.0.2 255.0.0.0
no shutdown
```
on router 1 define the "inside" and "outside"
```
interface fastethernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
```

then define the static route from the internal 192.168.0.0 network to the 30.0.0.1 network
```
config terminal
ip nat inside source static 192.168.0.1 30.0.0.1
```
The screenshot below is what the nat translations should be
![router1-nat-translations](https://user-images.githubusercontent.com/61421800/134943693-39b32411-4ce4-4b68-bf47-c61a35f0f42d.PNG)

then run the following commands on router 1

```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
access-list 1 permit 192.168.0.0 0.0.0.255
ip nat inside source list 1 pool test overload
```
at this point PAT should be working and the different PCs should be able to access the server at 20.0.0.2. On Router 1, it shows how the tcp ports are being used to track the connections

![router1-nat-translations-done](https://user-images.githubusercontent.com/61421800/134944401-89c284d1-4842-4d68-81a2-e5fd8bbd2ea4.PNG)


## Lab 5-3


set static route on CC border Router
```
ip route 0.0.0.0 0.0.0.0 219.93.144.1
```

defined inside and outside of NAT with commands
```
interface fastethernet 0/0
ip nat inside
exit
interface fastethernet 0/1
ip nat outside
```


```
ip nat inside source static 192.168.100.1 219.93.144.1
```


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



## troubleshooting
lab5-1: none
lab5-2: didn't set static route at first, also didn't do the `no shutdown`, so interfaces were not even up. 



Another oddity was that after setting up PAT the computers couldn't ping the Burlington Telecom Server, but then I pinged the Burlington Router then I was able to ping the Burlington Telecom Server and I didn't change anything. 

![packet-tracer-being-weird](https://user-images.githubusercontent.com/61421800/135729264-8f38835d-243d-4867-bf22-0f7e398bc23e.PNG)
