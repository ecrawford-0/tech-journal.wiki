## Introduction

Vyos is a console based networking application. For the initial setup it was simply used as a router, and also provided NAT for the clients on the network. Vyos is setup on `fw01`

- All initial config Week 1
  - [Interface config](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#interface-config)
  - [Setting the hostname](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#setting-the-hostname)
  - [Setting the Network Address](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#setting-the-network-interface)
  - [Setup NAT](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#setup-nat)
  - [Setup DNS Forwarding](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#setup-dns-forwarding)
- [Week 2 additions](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Vyos-Initial-Setup-and-Configuration#more-vyos-additions---done-in-week-2)
  - [Changing the default password for the vyos user](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#changing-the-default-password-for-the-vyos-user)
  - [Enabling ssh on the WAN interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#enabling-ssh-on-the-wan-interface)
  - [Allowing ssh access to vyos machine from rw machine](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#allowing-ssh-access-to-vyos-machine-from-rw-machine)
  - [Reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Vyos-Initial-Setup-and-Configuration#week-2-additional-configuration-reflections)

### Interface config

On `fw01` there were three different interfaces it was connected to

![vyos-vcenter-network-adapter-info](https://user-images.githubusercontent.com/61421800/149812598-d67fcc71-0dee-404c-a247-8aeb65836011.jpg)

### Setting the hostname

The hostname of the machine was changed from the default of `vyos` to `fw1-emily` with the following commands
```
configure
set system host-name fw1-emily
commit
save
```
![change-vyos-hostname](https://user-images.githubusercontent.com/61421800/149813222-6c9a778f-977f-427d-a6ea-c76472a480de.jpg)

### Setting the Network Interface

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


Next is to setup the gateway and DNS server. In this case both are set to the address `10.0.17.2` which is the SEC-350-Gateway.
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system-name server 10.0.17.2
```
![set-dns-and-gateway](https://user-images.githubusercontent.com/61421800/149817883-11b61b36-aa7a-49fb-99c1-f9057fc96358.jpg)

At this point the vyos machine should have network connectivity, to test this a simple ping to google.com is tested, and it is a success.

![deliverable2](https://user-images.githubusercontent.com/61421800/149817496-119544e6-7f38-48d2-9f6f-bd42f0a0ccbc.jpg)

### Setup NAT 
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

### Setup DNS Forwarding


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

## More Vyos Additions - Done in week 2

The initial setup of the vyos machine is set, but a view changes are needed such as changing the default user for the `vyos` user as well as enabling ssh access to allow remote access to the machine using rsa keys.


###  Changing the default password for the vyos user

```
config
set system login user vyos authentication plaintext password [new password]
commit
save
```

### Enabling ssh on the WAN interface

To start ssh on vyos run the following commands

```
config
set service ssh
commit 
save
```
Although if the service has already been started it will show a message that it already exists

![image](https://user-images.githubusercontent.com/61421800/150821087-a6759d77-315e-40b5-a5db-e9bb6ae8ab1c.png)


### Allowing ssh access to vyos machine from rw machine

First a keypair on `rw01` is generated with the following command

```
ssh-keygen
```
![ssh-keygen-generate-key](https://user-images.githubusercontent.com/61421800/151903943-bc49d381-565f-4c7a-afc5-bff848dd82c7.jpg)


Next ssh onto the fw01 machine using the `vyos` account
Then create a new user and follow the general syntax
```
config
set system login user [newuser] authentication public-keys 'emily' key "[copy the public key from rw here]"
set system login user [newuser] authentication public-keys 'emily' type ssh-rsa
```

![public-key-added-fw](https://user-images.githubusercontent.com/61421800/150838986-7f0416f7-409e-4fad-b7f6-e13b44410056.jpg)

Finally login to fw01 using the new user created with a key

![deliverable-1](https://user-images.githubusercontent.com/61421800/150839094-6d084c46-9bad-4586-ac82-bd6aba94c86c.jpg)

###  Week 2 additional configuration reflections

The most difficult part of this step was realizing that the ssh keys were generated on rw01, then copying the public keys to fw01. I also realized I that after I enabled ssh, I could login via ssh using the vyos account so the public key could be copied and pasted into fw01. Other than that this part of the lab was fairly straight-forward. 