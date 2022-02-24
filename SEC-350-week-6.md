
## Introduction

For this week rw01 was locked down by removing static route. Port forwarding was setup on fw01, a new jumpbox was setup and could be logged in via public keys. 

![SEC350-week4 table drawio (3) drawio (1)](https://user-images.githubusercontent.com/61421800/155439119-c6a557ce-33fc-434c-865f-138e865ce107.png)

- [Remove static routes on rw01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#remove-static-routes-on-rw01)
- [Port forwarding](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#port-forwarding)
- [Setup Jumpbox](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#setup-jumpbox) 
   - [netplan config setup](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-5/#step-1-networking-and-rename-machine)
- [Allow mgmt01 to ssh into any DMZ server](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6/#allow-mgmt01-to-ssh-into-dmz-server)
- [Setup ssh access from rw01 to jump](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#setup-ssh-access-from-rw01-to-jump)
- [SSH port forwarding](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#ssh-port-forwarding)
- [Passwordless account](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#passwordless-account)
- [Rsyslog on jump](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#rsyslog-on-jump)
- [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-6#reflection)
## Remove static routes on rw01 

At the moment rw01 has too much internal knowledge of the network with the static route, this needs to be removed with the following command 
```
sudo ip route del 172.16.50.0/29 via 10.0.17.113
```
![image](https://user-images.githubusercontent.com/61421800/154984432-a06f1ebf-a2b6-4989-8b1d-66a147d334c0.png)

## Port forwarding

On fw01 a new nat rule destination rule was created which is port forwarding so that any traffic on port 80 will be forwarded to web01.
```
set nat destination rule 10
set nat description rule 10 description HTTP->WEB01
set nat description rule 10 port 80
set nat description rule 10 inbound-interface eth0
set nat description rule 10 protocol tcp
set nat description rule 10 translation address 172.16.50.3
set nat description rule 10 translation port 80
```

![image](https://user-images.githubusercontent.com/61421800/154986049-ee18b591-e1ad-45a9-b112-13a47406b1af.png)

Then when trying to send a curl to the fw01's IP address it will return the webpage on web01.

![image](https://user-images.githubusercontent.com/61421800/154986373-bc4c9c4e-02bc-466e-bb4d-d416fae8d633.png)

## Setup Jumpbox

To setup the jumpbox mahine it was connected to the DMZ network and had the ip address `172.16.50.4/29` this was changed with netplan [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-5/#step-1-networking-and-rename-machine) to how set the networking and change the hostname for the machine.  


For the specifics for jumpbox below are the following files configurations

- /etc/netplan/00-installer-config.yaml

 ![image](https://user-images.githubusercontent.com/61421800/154991826-ccad6280-96ee-48cb-ba16-670c1d0a996c.png)
 
- /etc/cloud/cloud.cfg

![image](https://user-images.githubusercontent.com/61421800/154991993-f04ddce9-aa76-48f7-b852-aa825809dd4c.png)

- /etc/hosts

![image](https://user-images.githubusercontent.com/61421800/154992101-864abe96-ec2a-425a-8063-60d7548cf2a6.png)

Then with everything setup this is what the following looks like

![image](https://user-images.githubusercontent.com/61421800/154991247-70417470-c654-4a3b-a88d-1393aac5c886.png)

## Allow mgmt01 to ssh into DMZ server
The firewall rule on fw-mgmt is edited to allow mgmt01 to ssh into any server on the dmz on fw01, the LAN-TO-DMZ on fw01 was edited slightly to have the entire destination address 

```
delete firewall name LAN-TO-DMZ rule 20 destination address 
set firewall name LAN-TO-DMZ rule 20 description "allow mgmt to dmz"
```
![image](https://user-images.githubusercontent.com/61421800/155441320-b3f94041-1ce6-4c8e-ab56-f5ba19fcca58.png)


## Setup ssh access from rw01 to jump

At the moment its possible to ssh from mgmt01 to rw01 this was used for easy copying and pasting. First a new user was created on jump without a password with the following command 
```
sudo adduser emily -disabled-password
```

![image](https://user-images.githubusercontent.com/61421800/155002633-58426c4a-6fee-4447-b174-eb0204f4a413.png)

Then I became root and navigated to the home directory for the `emily` user. Then created the `.ssh` directory and copied the public key from rw01 to jump.

![image](https://user-images.githubusercontent.com/61421800/155003126-2e6b7dee-dfd5-47ba-9654-a2c4391b0bcf.png)

After I changed the permissions for the authorized keys and ssh file to be more restrictive 

![image](https://user-images.githubusercontent.com/61421800/155003651-676f78f1-b39f-4833-a8d3-33f410300498.png)

## SSH port forwarding 

Now ssh should be setup, but rw01 does not know how to get to jump. The following port forwarding rule was added on fw01

![image](https://user-images.githubusercontent.com/61421800/155244557-a28de4de-956a-4a3c-9bf3-ab550a51162a.png)


Then the firewall rule from WAN-to-DMZ was also updated
![image](https://user-images.githubusercontent.com/61421800/155019350-3f7a42f7-81ac-4086-8e6f-dc73fde6d1f7.png)

## Passwordless account 

First the user `emily` was created on jumpbox without a password using the following command
```
sudo adduser emily --disabled-password
```
![image](https://user-images.githubusercontent.com/61421800/155244811-242bd8ff-bf95-41e8-bac3-c26eb9315aaa.png)

After that I created the .ssh folder for the `emily` user, and moved the keys over with copy paste via putty terminals open on both rw01 and jump, then finally changed the keys ownership to be appropriate

![image](https://user-images.githubusercontent.com/61421800/155246933-a4af2902-1566-462c-879e-211f84272b58.png)

Then when sshing from rw01 to jump it will go through, but will show an error because the connection is going to another server. To fix this the known host file was deleted. 

![image](https://user-images.githubusercontent.com/61421800/155019309-32931cec-0282-4a81-bd30-5870d257fda8.png)

Finally passwordless ssh will work as expected.

![image](https://user-images.githubusercontent.com/61421800/155246163-31694354-e9a3-4865-9809-63f4ef309751.png)


A named admin account was created on jumpbox for mgmt to use. This account was named `emily-crawford`

![image](https://user-images.githubusercontent.com/61421800/155248809-1432d662-615b-48ca-b7a7-cb3fe94caf42.png)

## Rsyslog on jump

Both auth and authpriv messages were sent to be logged. Also the [high precision timestamps](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-standardizing-timezones) were sent.

![image](https://user-images.githubusercontent.com/61421800/155250837-135943fd-d933-4d6f-9a65-6ca2259d3c92.png)

On rw01 a few failed logins were made, before a successful one was made

![image](https://user-images.githubusercontent.com/61421800/155442343-06fce8d0-d208-4ddf-924b-16f08aa016d2.png)

Then when viewing on graylog both the success and failure logins are being captured.

![image](https://user-images.githubusercontent.com/61421800/155250341-03eec588-ca6b-46f9-9d35-b74b1b9a9d36.png)


## Reflection

For this lab it was pretty straight-forward. The only real issues was for the port forwarding I put the wrong IP address for ssh so it would try connect to the apache web server instead of the jumpbox. This was because I more or less copied the webserver port forwarding rule and forgot to change the IP address. Although this was a pretty easy fix. The only other small issue was that I mistyped the port to send the logs to, but I found the issue pretty quick from looking at the logs that showed it was being blocked because of the wrong port I wrote. Other than that this week was pretty easy. 