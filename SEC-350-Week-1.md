# Introduction

For this week several machines were configured and setup, these include 

- [vyos]()
- [web01]()
- [syslog]()


## Vyos

First the interfaces on vcenter were configured. 
![vyos-vcenter-network-adapter-info](https://user-images.githubusercontent.com/61421800/149812598-d67fcc71-0dee-404c-a247-8aeb65836011.jpg)

Next the hostname of the machine was changed from the default of `vyos` to `fw1-emily` with the following commands
```
configure
set system host-name fw1-emily
commit
save
```
![change-vyos-hostname](https://user-images.githubusercontent.com/61421800/149813222-6c9a778f-977f-427d-a6ea-c76472a480de.jpg)

Next is to edit the network interface, first to show the current interfaces use the following command 
```
configure
show interfaces
```
![default-vyos-interfaces](https://user-images.githubusercontent.com/61421800/149813736-be3cbf6b-2df5-442c-9e08-1bb8c441126b.jpg)

As shown in the screenshot, the interfaces `eth0`, `eth1` are configured to try obtain network info from dhcp. This is not ideal because dhcp is not setup. The delete command needs to be run to remove the dhcp address.
```
configure
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
commit
save
``` 

next to set the addresses for all the interfaces the following commands were run 
```
configure
set interfaces ethernet eth0 address 10.0.17.113/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit
save
```
This is what the interfaces look like now 

![interfaces](https://user-images.githubusercontent.com/61421800/149817956-1e60702c-6d41-4634-a7f0-7f9ee2eac190.jpg)


Next is to setup the gatewacy and DNS server. In this case both are set to the address `10.0.17.2` which is the SEC-350-Gateway.
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system-name server 10.0.17.2
```
![set-dns-and-gateway](https://user-images.githubusercontent.com/61421800/149817883-11b61b36-aa7a-49fb-99c1-f9057fc96358.jpg)

At this point the vyos machine should have network connectivity, to test this a simple ping to google.com is tested, and it is a success.

![deliverable2](https://user-images.githubusercontent.com/61421800/149817496-119544e6-7f38-48d2-9f6f-bd42f0a0ccbc.jpg)




## Web01

![dmz-vcenter-netadapter](https://user-images.githubusercontent.com/61421800/149818327-cc8e44b6-2563-47c5-9d3b-7b2e26895e34.jpg)

nmtui was used for setting the network information 

![nmtui-web01](https://user-images.githubusercontent.com/61421800/149820211-f6c44a5c-a8e2-4241-8f83-bcf588536ceb.jpg)


## back on fw1 

Next web01 was configured, see section below, after fw1 needs to be configured for NAT and DNS forwarding to allow web01 to have outside access.  NAT is first setup with the following commands 

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```
Below is what the nat rule looks like 

![nat-rule](https://user-images.githubusercontent.com/61421800/149821361-56feccb9-9a5f-43bf-abc4-b844d34de2a4.jpg)

Then with web01, try to ping 8.8.8.8, it should work. If it doesn't restart the network with the command 
```
sudo systemctl restart network 
```
Although dns forwarding has not been setup, so trying to ping `google.com` will not work

![deliverable3](https://user-images.githubusercontent.com/61421800/149822881-9cb98449-f692-450c-8244-da3068c13593.jpg)


Then going back on fw01 dns forwarding is setup with the following commands
```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```
Then going back on web01, it can ping google.com and 8.8.8.8

![deliverable-4](https://user-images.githubusercontent.com/61421800/149823644-a7e83716-302a-4116-ad35-d813d240aeb2.jpg)



## Syslog 

Next the machine log01 is setup, for the time being this will be placed on the DMZ, but it will be moved to a segmented part of the network at a later date.


![log-vcenter](https://user-images.githubusercontent.com/61421800/149823824-04aa264f-fffe-4887-932c-b3b4a6bb9700.jpg)

nmtui was used for setting the network connection as well as hostname

![log01-nmtui](https://user-images.githubusercontent.com/61421800/149824980-bcfb70cb-02c8-4307-ae1c-727efd94918e.jpg)

As well the user `emily-crawford` was created as another super user

![emily-crawford](https://user-images.githubusercontent.com/61421800/149824971-73573551-84fc-4c57-a3ab-55dabf50ff51.jpg)

To check network connectivity, was setup correctly `ifconfig` was used and checked as well as sending a ping to `8.8.8.8.8` and `google.com` 

![deliverable5](https://user-images.githubusercontent.com/61421800/149825041-b0f7840f-7b78-41a7-aa3a-9bb9807e97c8.jpg)



Then back on web01 install http with the command 
```
sudo yum install httpd -y
```
Enable and start the service 
```
sudo systemctl enable httpd
sudo systemctl start httpd
```

![service-started](https://user-images.githubusercontent.com/61421800/149831525-f3ee3053-51b7-4ab7-89ec-d942355b2881.jpg)

Then add http and https to the firewall with the commands
```
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --reload
```

![firewall-cmd-list-all](https://user-images.githubusercontent.com/61421800/149831528-f501345b-8228-4c6e-a69a-c6ff6b206fd6.jpg)

Next on rw1 add a static route to the 172.16.50.0/29 network via the WAN assignment

![static-route-added](https://user-images.githubusercontent.com/61421800/149832433-c8c054a3-dece-422d-8afe-3a16efb05628.jpg)

This allows for the webpage on web01 to be accessed from rw1

![deliverable6](https://user-images.githubusercontent.com/61421800/149832435-eebdd76a-ceeb-4435-b778-dc10b2b38ce6.jpg)

Next rsyslog service is configured on log01 which will allow it to receive syslog traffic from fw01 and web01. 

First the firewall on log01 is edited to allow traffic from port 514 via UDP and tcp 
```
sudo firewall-cmd --add-port=514/udp --permanent
sudo firewall-cmd --add-port=514/tcp --permanent
sudo firewall-cmd --reload
```

![log-firewall-ports-added](https://user-images.githubusercontent.com/61421800/149833591-ebdde094-25f0-467a-9dac-f0af57288474.jpg)

Next the file located in `/etc/rsyslog.conf' was edited so that the following lines were uncommented
 
![rsyslog-conf-edited](https://user-images.githubusercontent.com/61421800/149833890-9d8ea00d-259d-4b60-9e7b-dd13b7f8f15c.jpg)

after the rsyslog service was restarted and then the listening ports were listed out with the two commands
```
sudo systemctl restart rsyslog
netstat -tupan | grep 514
```

![restart-service-listening-ports](https://user-images.githubusercontent.com/61421800/149834240-0e43e1e7-8b2c-481f-9727-d0ef79e1ea8a.jpg)

Then on web01 the following rsyslog config file was created 

![web01-syslog-conf-file-created](https://user-images.githubusercontent.com/61421800/149834591-dd02584f-1d88-4dde-bc0f-0e1bfa5c10a8.jpg)

After rsyslog was restarted and a test message was sent 

![restart-rsyslog-web01](https://user-images.githubusercontent.com/61421800/149834852-9b1afebf-2a60-44fa-b72e-abda15814b22.jpg)


Then the logs should be going through on log01

![deliverable7](https://user-images.githubusercontent.com/61421800/149835769-d971223f-0861-4a9d-8408-146ac758145b.jpg)


 ***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Network-&-Security-Controls">⬅️ home</a>
</p>