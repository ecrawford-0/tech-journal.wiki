
## Introduction


![SEC350-week4 table drawio (3)](https://user-images.githubusercontent.com/61421800/153728094-987d4ed8-6b48-440e-be14-fba438f68755.png)

- [Remove static routes on rw01]()
- [Port forwarding]()
- [Setup Jumpbox]() 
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

## Allow mgmt01 to ssh into any machine

The firewall rule on fw-mgmt is edited to allow mgmt01 to ssh into any server on the dmz on fw01, the LAN-TO-DMZ on fw01 was edited slightly to have the entire destination address 

```
delete firewall name LAN-TO-DMZ rule 20 destination address 
set firewall name LAN-TO-DMZ rule 20 description "allow mgmt to dmz"
```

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

![image](https://user-images.githubusercontent.com/61421800/155004546-f84deb36-4bb9-467f-9bc4-1db33ad62979.png)

Then the firewall rule from WAN-to-DMZ was also updated
![image](https://user-images.githubusercontent.com/61421800/155019350-3f7a42f7-81ac-4086-8e6f-dc73fde6d1f7.png)

Then when sshing from rw01 to jump it will go through, but will show an error because the connection is going to another server. To fix this the known host file was deleted. 

![image](https://user-images.githubusercontent.com/61421800/155019309-32931cec-0282-4a81-bd30-5870d257fda8.png)

