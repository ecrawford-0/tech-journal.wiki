# Overview:
In this week I added the web01 machine and added the Apache service. I also had to deal with machine dhcp02 gone, and make FS01 the new dhcp server.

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

## How to add DHCP to FS01:
1. on ad01 Server Manager -> All Servers -> right-click FS01 -> Add Roles and Features -> Under Server Roles select DHCP Server -> Under Features tab -> Remote Server Admin Tools -> Role Administration Tools -> select DHCP Server Tools -> Install
2. After DHCP is done installing on ad01 -> click flag about "Post-deployment Configuration" -> click Complete DHCP configuration as shown in screenshot below:
![installDHCP1](https://user-images.githubusercontent.com/61421800/97500395-df9d5500-1945-11eb-8144-8e2408c5f247.PNG)
3. leave `Emily\emily.crawford-adm` for User Name and click commit

![installDHCP2](https://user-images.githubusercontent.com/61421800/97520644-18ebba00-1972-11eb-884f-5a07521d6d12.PNG)

4. go back to Server Manager -> All Servers -> right-click ad02 -> Add Roles and Features -> Under Features tab -> Remote Server Admin Tools -> Role Administration Tools -> select DHCP Server Tools -> Install
5. After DHCP Server Tools are installed go to FS01, right-click -> select DHCP manager
6. Under IPv4 -> Actions -> select "New Scope"
7. give the scope a name, such as emily.local scope
8. set start ip address to `10.0.5.150` and end ip address `10.0.5.175`
9. set subnet mask to `255.255.255.0`
10. skip ip ranges to exclude
11. decrease lease duration from 8 days to 1 day
12. select Yes, I want to configure these options now
13. set router address to `10.0.5.2` 
14. Where it says server name enter `fs01` -> click resolve, it should add the ip address 10.0.5.8
15. skip WNS Servers
16. select Yes, I want to activate this scope now
17. Finish wizard
18. Now go back to wks01 and select `Obtain an IP address automatically` and `Obtain DNS server address automatically`, and running ipconfig /all should show wks01 is using an ip address given by the dhcp server, FS01.
***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-7">⬅️  previous </a>
</p>

<p align="right">
    <a href=#> next ➡️  </a>
</p>
