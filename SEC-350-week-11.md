## Introduction

The new machine `zeek-emily` was added to the network. This machine has 2 interfaces one on the DMZ and the other on the MGMT network. Zeek was installed on this machine which is a network monitoring and threat hunting software. As well TLS was enabled for `log01`.

Below is the current Network Map: 

## Setup Zeek machine

First on vsphere another interface was added so this machine would be connected to both the DMZ and mgmt network

![image](https://user-images.githubusercontent.com/61421800/161569170-91c33305-5f35-48de-9ffe-b7d6a2211835.png)

After a named `sudo` user was created. After the networking was set

![image](https://user-images.githubusercontent.com/61421800/161571866-5cb37ac9-ec4d-415f-8965-79eb8188931f.png)

After the netplan was applied. There was an error shown, but this does not seem to have an impact on the networking 

![image](https://user-images.githubusercontent.com/61421800/161571034-8e0ca22a-e4d8-4afb-81cc-416a06ff0770.png)

Finally the hostname was changed to `zeek-emily` after editing the `/etc/hosts`, `/etc/cloud/cloud.cfg`  files then running the following command
```
sudo hostnameclt set-hostname zeek-emily
```


## Updating DNS and Firewall

Then on management a dns record for `zeek-emily` was created for the management interface. After a ping was sent to `zeek-emily` to make sure there was connectivity. 

![image](https://user-images.githubusercontent.com/61421800/161573494-2b2a6d1f-1682-4b44-88b8-f17b272772cb.png)
 

For the firewall a new rule was added to allow `zeek-emily` to access to internet to install packages
```
set firewall name DMZ-to-WAN rule 40 action accept 
set firewall name DMZ-to-WAN rule 40 description "allow zeek-emily to temporarily access the internet"
set firewall name DMZ-to-WAN rule 40 description source address 172.16.50.3
```

![image](https://user-images.githubusercontent.com/61421800/161574614-0d01817b-41ee-4b76-963f-808f723ab8cc.png)


## Install ntp 

```
sudo apt install ntp 
```

![image](https://user-images.githubusercontent.com/61421800/161575754-0fd85d1a-2f55-4e72-bea2-6272d7cb6040.png)

Then to make sure ntp is running the following command was used

```
ntpq -p
```
![image](https://user-images.githubusercontent.com/61421800/161576491-6787d889-cdba-48ab-9251-3886ee1f5048.png)

## Install Zeek

First before installing Zeek, the existing packages were updated with the following command
```
sudo apt udpate
```

![image](https://user-images.githubusercontent.com/61421800/161576997-a08c355d-f9f5-4e87-a276-a95357f389e4.png)

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null

sudo apt update
sudo apt install zeek
```