# Overview:
In this week I added the web01 machine and added the Apache service. I also had to deal with machine dhcp02 gone.

# Lab notes:

First I configured web01 to be like below: using `nmtui` 
|IPv4 configuration | ip address  | gateway   | DNS servers     | Search domains | hostname | 
| ----------------| ----------- | --------- |---------------- |----------------| -------- |
|  manual         | 10.0.5.4/24 |  10.0.5.2 |  10.0.5.6       | emily.local    | web01-emily

*Next I changed the hostname and added a named superuser see [week 3](https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-3) notes. 

Next I had to change the configuration of wks02, so it would use a static ip instead of one assigned by dhcp.  
| ip address | subnet mask   | default gateway | preferred DNS server address|
| ---------- | ------------- |---------------- |-----------------------------|
| 10.0.5.150 | 255.255.255.0 | 10.0.5.2        | 10.0.5.6                    |

After web01 has been configured and wks02 had network connectivity, disabled the ability to ssh onto the web01 machine via ssh. See [week 4](https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-4#securing-ssh) notes. I also added a DNS record for web01 on ad02 via the DNS manager which allows for me to communicate to web01 using its name instead of its ip address. 

Next I installed Apache on web01 by running the command `sudo yum install httpd`. I also had to allow http and https through the firewall by typing the commands `firewall-cmd --add-service=http --permanent` and `firewall-cmd --add-service=https --permanent`. After the firewall was reloaded with the command `firewall-cmd --reload`, both http and https were allowed through the firewall.

At this point the wks02 should be able to browse to web01-emily/ and reach the Apache HTTP server test page. Next I created a new page called `index.html`, and I commented out all the contents of `/etc/httpd/conf.d/welcome.conf`. I reloaded httpd with the command `systemctl reload httpd`now when I browse to web01-emily, index.html appear instead of the test page.

Next I added installed to web01 with the command `yum install php`. 

Next I added web01 to the emily.local domain. I ran the command `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd` to install realmd. Next I made sure the time on web01 was set to New York EDT, as that was the timezone of all my other machines using the command `timedatectl`, the output was correct, so I then proceeded to add web01 to the emily.local network by running the command `realm join --user=emily.crawford-adm@emily.local emily.local`


## How to install Apache on web01:
1. run command `sudo yum install httpd`
2. Allow http through firewall with command `firewall-cmd --add-service=http --permanent`
3. Allow https through firewall with command `firewall-cmd --add-service=https --permanent`
4. Reload firewall with command `firewall-cmd --reload`
5. Start and enable httpd with commands 'systemctl enable httpd' and `systemctl start httpd`
6. On wks01 enter `web01-emily` into web browser, test page should be present

## How to join linux machine to domain:
1. Install realmd with command `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
2. Join domain with command `realm join --user=emily.crawford-adm@emily.local emily.local`

***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-7">⬅️  previous </a>
</p>

<p align="right">
    <a href=#> next ➡️  </a>
</p>
