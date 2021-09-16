# Introduction

For this week the focus was on Passive Recon. The other assignment related to setting up a Kali VM. 

- [passive recon](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-1#passive-reconnaissance-and-tool-usage)
- [Chrome Remote Desktop on Kali](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-1#assignment-12)

## Passive Reconnaissance and tool usage

Passive reconnaissance is a form of gathering information without directly interacting with the selected target. Below are some useful information to be looking for when in the passive recon phase:

- Network info such as ip addresses/ranges and domain info 
- System's server name and ip 
- Applications running 
- Security Tools running such as Firewalls, IPS, and any Endpoint Protection
- People, the admins, engineers, developers
- Partners such as vendors and hosting providers

Below are some tools which can be helpful in passive reconnaissance. 

### Google Search engine: 
Certain Google queries can be used with certain operators to narrow down a search. queries include: `inurl:[criteria]`, `intitle:[criteria]`, `filetype:[file extension]`

### nslookup
The nslookup command can be used to easily grab the public ip address of a given domain name. 

![nslookup](https://user-images.githubusercontent.com/61421800/132780378-1c6a5193-0358-4220-b42f-da09f9dab548.PNG)


### [ICANN lookup](https://lookup.icann.org/lookup)
 The ICANN stands Internet Corporation for Assigned Names and Numbers. This tool always to lookup current registration data for a domain name or ip address and access information such as  registry domain id, domain status, nameservers, as well as information about authoritative servers. 

![icann](https://user-images.githubusercontent.com/61421800/132781516-a76e3e39-2089-480e-8559-24cdd44023b1.PNG)

### [Shodan](https://www.shodan.io/) 

Shodan is a tool which describes itself as "the world's first search engine for Internet connected devices". Shodan can find information about any open ports, and can even find vulnerabilities for a given ip address or domain name as well.

![shodan](https://user-images.githubusercontent.com/61421800/132781610-e2dd4a74-4ab0-4279-be14-0e5aec08fa0b.PNG)

### [Netcraft](https://www.netcraft.com/)

Netcraft is another powerful search engine tool. The `site report` search can be useful for gaining information on a particular site. It can find technology used on the site such as application server, advertising networks, hosting history, any web trackers and more.

![netcraft](https://user-images.githubusercontent.com/61421800/132781755-3a40276b-9f73-46dc-a993-ba8c41f4cbd6.PNG)
 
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

***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SEC-335:-Ethical-Hacking-and-Pen.-Testing">⬅️ home</a>
</p>