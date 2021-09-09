# Introduction

For this week the focus was on Passive Recon. The other assignment related to setting up a Kali VM. 

## Assignment 1.2
For this assignment the main goal was to install Chrome Remote Desktop on a Kali VM. This allowed for the VM to be accessed without the need to connect to the vpn, then access the VM through vcenter. After the Kali VM connected to the target network with wireguard. Below are all the steps taken for the assignment.

After logging into the VM, I changed the default password for my account. I ran the following command to do so. 
```
passwd
```
![change-passwd](https://user-images.githubusercontent.com/61421800/132770966-e7709c56-757c-4cc6-bbf9-575e607c2ae9.PNG)

After the password was changed, I created a new gmail account and used [this](https://www.fakenamegenerator.com/) fake persona generator website to create info for my account. Next I signed into this new persona and allowed Chrome Remote Desktop to access the Kali machine. After the device could be accessed remotely. 

![kali-vm-online](https://user-images.githubusercontent.com/61421800/132771311-25002c7a-d06c-4499-9442-4e591d87bcde.PNG) 

Now I could logout of the kali machine, but I could access the kali machine over remote desktop. Next I connected the kali machine to the target network with the following command 

```
sudo sudo nmcli connection import type wireguard file wg0.conf
```

## Passive Reconnaissance and tool usage

Passive reconnaissance is a form of gathering information without directly interacting with the selected target. Below are some useful information to be looking for when in the passive recon phase:

- Network info such as ip addresses/ranges and domain info 
- System's server name and ip 
- Applications running 
- Security Tools running such as Firewalls, IPS, and any Endpoint Protection
- People, the admins, engineers, developers
- Partners such as vendors and hosting providers

Below are some tools which can be helpful in passive reconnaissance. 

- ### Google Search engine: 
Certain Google queries can be used to s
