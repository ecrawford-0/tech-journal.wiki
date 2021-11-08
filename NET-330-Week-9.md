## Introduction

For this lab ACLs were configured on the routers. Below is an overview of the network.

![network-overview](https://user-images.githubusercontent.com/61421800/140788811-ba80c0a7-1a66-4dfc-87bb-d742bf797cdd.PNG)


For creating a standard ACL the following syntax were used
```
ip access-list standard [enter name of ACL]
```
After the deny/permit rules need to be added
```
[deny/permit] [ip address] [wild card-subnet mask]
```
Finally since with ACLs are deny everything by default, the following command is used to permit access
```
permit any 
```

Next the ACL needs to be applied to a specific interface 
```
interface [enter the interface name and number]
ip access-group [name of ACL] [direction either in or out]
```


On Router 3 a standard access list was configured with the following commands.
```
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any

interface serial 0/0/0 
ip access-group STND-1 in
```


For creating an extended ACL the following syntax were used

```
ip access-list extend [name of ACL]

```
Then on Router 2 the following commands were used

```
ip access-list extended EXTEND-1
deny tcp 192.168.10.0 0.0.0.0.255 host 200.200.200.1
deny udp 192.168.10.0 0.0.0.0.255 host 200.200.200.1
deny ip 192.168.10.0 0.0.0.0.255 host 200.200.200.1
permit ip any any

interface serial 0/0/0
ip access-group EXTEND-1 out
```


Below is a screenshot of the access-list\




Config only mail access to mail server
```
ip access-list extend MAIL-ACCESS
permit ip any host 192.168.20.200 
deny ip any host 192.168.20.200
permit ip any any 

interface FastEthernet 0/0
ip access-group MAIL-ACCESS out
```

ip access-group extend WEB-ACCESS
permit tcp any host 192.168.20.201 eq www
deny ip any host 192.168.20.201
permit ip any any

interface FastEthernet 0/0
ip access-group WEB-ACCESS out
```


To verify that the mail ACL is using a ping should fail, but using telnet to connect to the mail server on port 25 will succeed. 

![mail-working](https://user-images.githubusercontent.com/61421800/140788355-c6008010-a266-4a11-ae99-25cf50d8a06b.PNG)

Below is a screenshot of the access list on Router 1 after limiting  the web and mail access. 

![access-lists](https://user-images.githubusercontent.com/61421800/140788459-8a720a48-132d-4c12-8400-ed3b7cc47c74.PNG)


## troubleshooting

Getting the direction of traffic was a little challenging. Also when tryin  
