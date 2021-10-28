## Introduction

For this lab a home pentest environment was setup. In this environment it consists of a kali machine which is the attacking machine. A vulnerable CentOS machine which the the target. A VyOS machine for routing, and a VPN installed on the kali machine to connect to the vulnerable CentOS machine.

| Machine Name | IP Address(s) |
| ------------ |  ------------ | 
| kali-lab     | 192.168.229.129 (eth0) and 10.0.99.100 (wg0) | 
| cupcake      | 10.0.5.50 (eth0 from dhcp) |
| vyos-lab     | 192.168.229.10 (eth0) and 10.0.5.2 (eth1) |

Steps: 
- [Networking setup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335---Floating-Lab#networking-setup)
- [Kali setup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335---Floating-Lab#kali-setup)
- [Vyos setup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335---Floating-Lab/#vyos-setup)
- [Vulnerable CentOS setup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335---Floating-Lab/#vulnerable-centos)
- [Wireguard setup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335---Floating-Lab#vpn-to-target-network)

## Networking setup
Before creating any of the virtual machines the network needs to be changed on vmware workstation. VMNET 4-6 were newly created.

![vmware-change-virtual-network-editor](https://user-images.githubusercontent.com/61421800/137508204-721b1c82-6d69-40d8-871f-9094ff28af03.PNG)

## Kali setup

Next the kali machine which is used for attacking the vulnerable centos machine was created. Although I downloaded the vm given and did not setup from an iso. So the next step was to create a clone by right-clicking the machine -> `manage` -> `clone`

![clone-kali](https://user-images.githubusercontent.com/61421800/137508457-f17220a5-c5a2-46ec-bc7c-2a4c2be0f471.png)

Then I went through the wizard steps. First I selected to create the clone from the current state of virtual machine. 

![clone-kali-wizard1](https://user-images.githubusercontent.com/61421800/137508460-d65b3546-34b0-45c4-aeb4-681ffaeea70f.png)

Next selected the option for creating a linked clone instead of a full clone.

![clone-kali-wizard2](https://user-images.githubusercontent.com/61421800/137508462-2b2bb38f-369f-49dc-95f8-bdf2ab61f073.png)

Next I named the new machine `kali-lab`, and saved it to a folder with the other vms for the floating lab.

![clone-kali-wizard3](https://user-images.githubusercontent.com/61421800/137508463-2e90b8db-0401-4b54-87e7-3d76e2e7a2b7.png)

Finally the cloning process was successful and the machine is ready to use.

![clone-kali-wizard4](https://user-images.githubusercontent.com/61421800/137508467-768b831e-2928-478b-8496-70115a5a1793.png)

Finally this new linked clone can be powered on. I then tested that connectivity was functioning and sent a ping to google.com

![deliverable1](https://user-images.githubusercontent.com/61421800/137510158-05679453-f188-4c49-8e86-eed6eee47fa2.PNG)

### Reflection 
For this first section it was fairly straightforward and I luckily didn't have any issues which occurred at this step. Although I think this was due to the fact that I started from the vm not an iso. So there were less steps for me to do and possibly mess up. 

## Vyos setup
For the vyos machine it acted as the router for the home network. Like the kali machine I simply downloaded the given vm file and did not create from a brand new iso. 
After I changed the network adapters to be NAT instead of bridged and connected to `VMNET0` which is the default.

![vyos-NAT](https://user-images.githubusercontent.com/61421800/137515422-6902ccd4-9772-4b9a-8cda-49c4d9695787.PNG)

After I turned on the machine then logged in. Since I downloaded the vyos vm instead of iso I didn't need to setup the machine, but if I did after logging in the image would need to be installed to the hard drive and run the following command 

```
install image
```

Next before clones of the vm can be created the MAC address of the machine needs to be deleted as it could cause conflicts. The following commands were used
```
delete interfaces interfaces ethernet eth1 hw-id
delete interfaces interfaces ethernet eth0 hw-id
```
![delete-interfaces](https://user-images.githubusercontent.com/61421800/137517674-0f9a5b6e-fa28-409e-b74a-8ec6d866e4be.PNG)

To verify the booth file should have no info for interfaces eth0 or eth1. 
 
```
more /config/config.boot
```

![no-interface](https://user-images.githubusercontent.com/61421800/137517676-91771876-028a-40db-9a9d-01cbde75bd37.PNG)

Now the machine can be cloned although this time it is cloned from a snapshot of the machine. The snapshot was created and named

![vyos-snapshot](https://user-images.githubusercontent.com/61421800/137518492-afa03c5d-f77d-4024-8994-43af4a99bd51.png)

![vyos-snapshot1](https://user-images.githubusercontent.com/61421800/137518494-7b4de1cd-651a-4686-9ba2-9d49b9fd7435.png)

Next the cloning process is much the same as cloning the kali machine from earlier, except instead the clone is from the base snapshot instead. The clone was also renamed to `vyos-lab`

![vyos-clone](https://user-images.githubusercontent.com/61421800/137518967-080211ed-e32e-4007-b448-416c392247e9.PNG)

After turning on the machine it needs to have its interfaces set as currently there is nothing

![lab-no-interfaces](https://user-images.githubusercontent.com/61421800/137520179-86c6c46d-f73d-4c75-ba06-df8c565e25f5.PNG)

Before that the vm was given another network adapter set as `NAT` connected to `VNnet5`.

![vyos-lab-vmnet5](https://user-images.githubusercontent.com/61421800/137520188-6b08ba5a-01cb-457f-9557-a1671fa0d38c.PNG)

To set the interfaces the following commands were run
```
configure
set interfaces ethernet eth0 description "NAT on VMNET8"
set interfaces ethernet eth0 address 192.168.229.10/24

set interfaces ethernet eth1 description "NAT on VMNET5"
set interfaces ethernet eth1 address 10.0.5.2/24
```

Next the next hop or gateway address needs to be set. 
```
set protocols static route 0.0.0.0/0 next-hop 192.168.229.2
```

The dns server address is also set
```
set system name-server 192.168.229.2
```

Finally to save all the changes the following commands were run
```
commit 
save
```

Now everything should be set and the machine should be able to ping google.com
![deliverable-2](https://user-images.githubusercontent.com/61421800/137521492-07d2b0c9-60aa-4457-bbb6-b925e38705d2.PNG)


### Reflection

Much like the previous section it went fairly smoothly and I didn't have big issues with the setup of vyos. This could have also been done to the fact I started from the vm and not an iso file. One thing I found slightly confusing was the command syntax was a little different than a standard linux system. Although once I realized this it wasn't much of an issue. 

## Vulnerable CentOS
Next the vulnerable machine running CentOS 6.5 is deployed on the network. This time instead of the machine already created this machine was setup with the New Virtual Machine Wizard. CentOS 6 64-bit was specified as the version.


![centos6-5-wizard](https://user-images.githubusercontent.com/61421800/138572443-63149936-8feb-4f95-9351-1b9148ca603c.PNG)

Next the network adapter was changed to be NAT connected to VMnet5

![centos6-5-vmnet-5](https://user-images.githubusercontent.com/61421800/138572442-e44e58c4-e283-47bd-9a5e-e30a354130c7.PNG)


The iso was also directly specified to the location downloaded to my host machine.

![centos6-5-iso-specified](https://user-images.githubusercontent.com/61421800/138572441-d68bd124-f7f6-4d4f-88d2-e032cdefa0b1.PNG)


Finally the machine can be booted up. When getting to the screen for testing the media before installation, skip this step.  


![disc-format-screen](https://user-images.githubusercontent.com/61421800/138572444-4c78e997-f70f-4b34-9265-71d12a8c155e.PNG)

Next there was more installing for centos. The hostname was set to just `centos`

![centos-hostname](https://user-images.githubusercontent.com/61421800/138572905-f06cbfab-e8f3-4bf0-a671-2ea78ebf742a.PNG)

 
The installation was also configured to use all the space on the machine.

![installation-use-all-space](https://user-images.githubusercontent.com/61421800/138572910-c88dc8c0-2ee3-4220-b999-8f6ab4385662.PNG)

A webserver was also installed on the centos machine and was customized as well.

![install-webserver](https://user-images.githubusercontent.com/61421800/138572940-40fc4d08-8c8d-4013-9433-5de0a95c5e83.PNG)

The `Development tools` and `Server Platform Development` were also selected.

![installing-development-tools](https://user-images.githubusercontent.com/61421800/138572950-bbbcc471-c484-409e-a080-cc01c9658ad3.PNG)

Finally installation was completed the root user can be logged in

![success-centos-login](https://user-images.githubusercontent.com/61421800/138573650-6da5f4af-0af2-464a-b627-85ebaccfda4c.PNG)

Next the deployer account was added and given a password

![add-deployer-user](https://user-images.githubusercontent.com/61421800/138573659-5e1f7427-40af-421b-be4b-43f62008a4c0.PNG)


Next the `/etc/sudoers` file was edited and a comment was removed to allow users of the wheel group to run all commands. As by default this is commented out and not allowed.

![sudoers-file-edited](https://user-images.githubusercontent.com/61421800/138573667-fe4934d6-0e3a-4529-928b-b7ef06f7fbec.PNG)


Next the MAC address of the machine needs to be removed. First the file located at `/etc/sysconfig/network-scripts/ifcfg-eth0` was changed. To look like the following

![edit-ifcfg-eth0-changes](https://user-images.githubusercontent.com/61421800/138576593-733d12ef-fe98-429d-a82d-16d70068be2b.PNG)

Although there is also a file called `/etc/udev/rules.d/70-persistent-net.rules` and it includes the MAC address and this file needs to be deleted.
 
![delete-70-persistent-net-rules](https://user-images.githubusercontent.com/61421800/138576595-4f8692fd-4f21-4271-a2ee-a925c81218ed.PNG)

After vmware tools is installed on the machine, from vmware the disc is placed on the machine and is then mounted to the directory `/mnt` with the command 
```
mount /dev/cdrom /mnt
```
Inside the disc there is the installer and it is copied out and placed in the `/tmp` directory with the following command 
```
tar xf VmwareTools-10.3.21-14772444.tar.gz
```
The perl script `vmware-install.pl` needs to be run but is first given execute permissions with the following command.
```
chmod +x vmware-install.pl
```
![install-vmtools-1](https://user-images.githubusercontent.com/61421800/138576596-9ed56f40-5984-483e-8da3-f71b2e32ad9c.PNG)

Once the script is executed it starts installing vmware tools. All the defaults were selected except for the options of allowing shared folders between host and vm as well as disabling copying/pasting between the host and vm.

![no-shared-folders](https://user-images.githubusercontent.com/61421800/138576597-ddbbee8e-fd2c-4924-b2f7-a35564d33cb7.PNG)

![no-copy-paste](https://user-images.githubusercontent.com/61421800/138576598-ca44b018-854a-4cba-a1e7-c2f77f5456c1.PNG)


![vmware-tools-done](https://user-images.githubusercontent.com/61421800/138576600-1cd7eae9-179b-42f3-8373-91f6b4e9eb9c.PNG)

After installation has finished the installer was removed from the `/tmp` directory. As the base vm is ready to be cloned.

![clean-tmp-file](https://user-images.githubusercontent.com/61421800/138576601-6229d6f4-8d78-40b1-a304-f6a5dc6fcbfd.PNG)

Although the iso which installed centos was removed by unchecking the boxes `Connected` and `Connect at power on`

![cdrom-removed](https://user-images.githubusercontent.com/61421800/138576603-670f437f-00fc-47ce-82d3-0dcbc150cb23.PNG)

Next the machine was powered off and a snapshot was taken.

![create-snapshot](https://user-images.githubusercontent.com/61421800/138576604-0cbc3234-7637-44cb-8563-616de59c2c2c.png)

Then the machine was cloned from the snapshot and given a name, but it was not turned on just yet.

![clone-from-snapshot1](https://user-images.githubusercontent.com/61421800/138576605-7a62cea0-0f37-47e4-9900-bfba46f19a44.PNG)

![named-cupcake](https://user-images.githubusercontent.com/61421800/138576606-8b4d62ed-c865-41a0-96e6-e6f2df75eb67.PNG)

For this particular machine it will use dhcp from the vyos machine to receive the ip address. On the vyos machine I set ssh to listen on the ip address `192.168.229.10`. This would allow my host machine to ssh into vyos.
```
config
set service ssh listen-address 192.168.229.10
commit
save
```

![vyos-set-listen-address](https://user-images.githubusercontent.com/61421800/138576607-5cae43ff-dd35-4f78-b17c-bb69b40e8942.PNG)

Next I sshed in the vyos machine from my host and copied the following dhcp configuration. 

```
set service dhcp-server global-parameters 'local-address 10.0.5.2;'
set service dhcp-server shared-network-name DHCPPOOL authoritative
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 default-router '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 dns-server '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 domain-name 'range.local'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 lease '86400'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 start '10.0.5.50'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 stop '10.0.5.100'
commit
save
```


![copy-dhcp-settings](https://user-images.githubusercontent.com/61421800/138576609-d482a2b2-b78d-4561-b6c0-90061efbb462.PNG)


Then on the cupcake machine the deployer account was signed in and it was checked that it had an ip address. 

![cupcake-ip](https://user-images.githubusercontent.com/61421800/138576610-09b2664e-a18b-49e7-bc85-ad41f462159a.PNG)

Then from the vyos machine the cupcake machine was successfully pinged.


![vyos-ping-cupcake](https://user-images.githubusercontent.com/61421800/138576611-90cd2867-4590-4165-99b8-69b891a4d2e7.PNG)




### Reflection

For this section most of it was fairly simple although I did have issues when I tried to ssh into the vyos machine. First it said Expired in transit, so I ran a nslookup command to see where the packets were going. I noticed that for some reason it didn't go through the vmnet interface and instead when to the wifi interface and then would get stuck between 10.0.0.111 and 10.0.0.7 for some reason. The first fix I tried was to set a static route but that didn't work. Eventually from hours of troubleshooting I found that on VMnet8 at some point I turned off dhcp, and when I turned it back on it fixed the issue. It also didn't interfere with any of the other ips set which was good. 


![traceroute-to192-168-229-10-stuck](https://user-images.githubusercontent.com/61421800/138576608-500598f8-e34a-4e26-ab1e-e52c09b145b5.PNG)

## VPN to target network 

Finally the last part is to setup a wireguard vpn that can allow the kali machine to connect to the vulnerable centos machine. The first step is to install wireguard with the command
```
sudo apt install wireguard
```


![install-wiregaurd](https://user-images.githubusercontent.com/61421800/138576548-855f8b53-1870-4a82-b951-ad4b546ec7a4.PNG)


Next navigate to the `/etc/wireguard` directory. After run the following command
```
unmask 077
``` 

This will set it so any new files created will have the same permission level of 077 which will only allow the creator of the file to read and write. Then a private and public key pair generated in the following command. 

```
wg genkey | tee privatekey | wg pubkey > publickey
```

First the private key is created and with it the public key is generated from the private key.


![wiregaurd-gen-pub-priv-keys](https://user-images.githubusercontent.com/61421800/138576547-6b66084e-ee71-4af0-9bdf-5cb9231d5afd.PNG)

After on the vyos machine a keypair is generated. For the ease of copying and pasting using my host machine I sshed into the vyos machine.

![set-wireguard-interface](https://user-images.githubusercontent.com/61421800/138576546-91b6bc19-af85-4818-888d-b2cae97653ee.PNG)


In the configuration the wireguard interface is set to have the ip address, allowed ip address, the public key from the kali machine, and port number. Below are all the commands used for configuration

```
set interfaces wireguard wg0 private-key default

set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer namegoeshere allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer namegoeshere pubkey keygoeshere
set interfaces wireguard wg0 port '51820'
commit
save
exit
```
After all the changes are saved the public of the vyos machine can be viewed with the following command 
```
show interfaces wiregaurd wg0 public-key
```

![more-vyos-wiregaurd](https://user-images.githubusercontent.com/61421800/138576545-03c73c29-c3d2-461e-826c-a82cc2212895.PNG)

Then going back to the kail machine a new file called `wg0.conf` was created. Below are the lines from the configuration file
```
[Interface]
PrivateKey = [The private key generated on the kali machine would go here]
Address = 10.0.99.100/24
[Peer]
PublicKey = ffcpMl/4yQifOvRrag79G2LYe29ItCnCLvJX73OCaAw=
EndPoint = 192.168.229.10:51820
AllowedIPs = 10.0.99.1/32, 10.0.5.0/24
``` 

![wiregaurd-conf-file-kali](https://user-images.githubusercontent.com/61421800/138576544-0eb6e304-150c-44e8-b26f-c53ebbc2ade3.PNG)

After if the configuration file is correct than the interface can be turned on 
```
sudo wg-quick up wg0
``` 

![wg-up](https://user-images.githubusercontent.com/61421800/138576543-581302a7-bbde-4488-9b6b-12d5934394f5.PNG)

Running `ip a` should so that there is another interface and will have the ip address of `10.0.99.100`. The kali machine can also ssh into the centos machine. 

![deliverable-4](https://user-images.githubusercontent.com/61421800/138576542-00daaa98-1d4f-4daf-a51a-b5dadb16a98f.PNG)

If the kali machine is turned off the wiregaurd vpn will also shut off and will need to be turned back on with the `wg-quick` command.

### Reflection

For this section I thought it was fairly simple. One thing that could have gone wrong could be possibly mixing up the private key and public keys and using them incorrectly. Or another issue could have been if I mis-copied the wiregaurd configuration since that would have definitly caused issues. Although luckily I didn't have any key mixups for this section. 