## Introduction

For this lab a home pentest environment was setup. In this environment it consists of a kali machine which is the attacking machine. A vulnerable CentOS machine which the the target. A VyOS machine for routing, and a VPN installed on a xubuntu machine. 

 
## Networking setup
First the network setting for vmware workstation were changed so that vmnet 4-6 were created. 

![vmware-change-virtual-network-editor](https://user-images.githubusercontent.com/61421800/137508204-721b1c82-6d69-40d8-871f-9094ff28af03.PNG)


## Kali cloning


Next I downloaded the kali vm and created a clone of it 

![clone-kali](https://user-images.githubusercontent.com/61421800/137508457-f17220a5-c5a2-46ec-bc7c-2a4c2be0f471.png)

Then I went through the wizard steps 

![clone-kali-wizard1](https://user-images.githubusercontent.com/61421800/137508460-d65b3546-34b0-45c4-aeb4-681ffaeea70f.png)
![clone-kali-wizard2](https://user-images.githubusercontent.com/61421800/137508462-2b2bb38f-369f-49dc-95f8-bdf2ab61f073.png)
![clone-kali-wizard3](https://user-images.githubusercontent.com/61421800/137508463-2e90b8db-0401-4b54-87e7-3d76e2e7a2b7.png)
![clone-kali-wizard4](https://user-images.githubusercontent.com/61421800/137508467-768b831e-2928-478b-8496-70115a5a1793.png)

Finally this new lined clone can be powered on and ping google.com

![deliverable1](https://user-images.githubusercontent.com/61421800/137510158-05679453-f188-4c49-8e86-eed6eee47fa2.PNG)



## Vyos setup

For vyos I downloaded the vm. I changed the network adapters to be NAT instead of bridged 

![vyos-NAT](https://user-images.githubusercontent.com/61421800/137515422-6902ccd4-9772-4b9a-8cda-49c4d9695787.PNG)

After I turned on the machine then logged in. Since I downloaded the vyos vm instead of iso I didn't need to setup the machine, but if I did after logging in the image would need to be installed to the hard drive and run the following command 

```
install image
```
Next before clones of the vm can be created the MAC address of the machine needs to be deleted as it could cause conflicts 
```
delete interfaces interfaces ethernet eth1 hw-id
delete interfaces interfaces ethernet eth0 hw-id
```
![delete-interfaces](https://user-images.githubusercontent.com/61421800/137517674-0f9a5b6e-fa28-409e-b74a-8ec6d866e4be.PNG)

Looking at the boot file will show nothing for eth0 or eth1
 
```
more /config/config.boot
```

![no-interface](https://user-images.githubusercontent.com/61421800/137517676-91771876-028a-40db-9a9d-01cbde75bd37.PNG)

Now the machine can be cloned although this time it is cloned from a snapshot of the machine. The snapshot was created and named

![vyos-snapshot](https://user-images.githubusercontent.com/61421800/137518492-afa03c5d-f77d-4024-8994-43af4a99bd51.png)
![vyos-snapshot1](https://user-images.githubusercontent.com/61421800/137518494-7b4de1cd-651a-4686-9ba2-9d49b9fd7435.png)

Next the clone process is much the same except instead the clone is from the base snapshot instead. The clone was also renamed to `vyos-lab`

![vyos-clone](https://user-images.githubusercontent.com/61421800/137518967-080211ed-e32e-4007-b448-416c392247e9.PNG)

After turning on the machine it needs to have its interfaces configured 
![lab-no-interfaces](https://user-images.githubusercontent.com/61421800/137520179-86c6c46d-f73d-4c75-ba06-df8c565e25f5.PNG)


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


## Vulnerable CentOS

## VPN to target network 