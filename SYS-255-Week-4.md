# Overview:
This week was about DHCP and configuring the dhcp01, SSH and how to make it more secure, and Linux file permissions. 

## Lab notes:

The first thing that was done was on ad01 turn off Internet Explorer Security Configuration for Administrators. After that PuTTY was downloaded and when running the application this was the configuration to connect to the dhcp01 machine. 

|   host name |  port  |   connection type   |  
| ----------- | ------ | ------------------- |
| dhcp01-emily|   22   |        SSH          |

Once logged in dhcp was installed using the command `sudo yum install dhcp`. After installed the configuration file was edited. This file's location is at /etc/dhcp/dhcpd.conf. The original configuration was edited to include the following: 
 
    subnet 10.0.5.0 netmask 255.255.255.0 {
     
        option routers 10.0.5.2;

        option subnet-mask 255.255.255.0;

        option domain-name "emily.local";

        option domain-name-servers 10.0.5.5;

        range 10.0.5.100 10.0.5.150;

    }    
The documentation to the dhcpd.conf page is [here](https://kb.isc.org/docs/isc-dhcp-41-manual-pages-dhcpdconf). 
After saving the file the system control program was used to start the dhcp program using the command `systemctl start dhcp`, after dhcp was enabled using the command `systemctl enable dhcp`. If the config files were to be changed, dhcp would needed to be restarted using the command `systemctl restart dhcpd`. The next part was to allow dhcp through the firewall permanently. This was accomplished using the command `firewall-cmd --add-service=dhcp --permanent` then reloading using the command `firewall-cmd --reload`.

wks01 was configured to use a dynamic ip address given by dhcp instead of having it set to the static ip address. To view the process of wks01 receiving an ip address from dhcp01 the command `ipconfig /release` is run, and this is releasing the current ip address back into the pool of ip addresses which can be assigned to another device by dhcp. Then the command `ipconfig /all` is run, and this renews the lease and this is when wks01 gets its new ip address. 

## DHCP related terms:

**DORA process:** Acronym standing for **D**iscover, **O**ffer, **R**equest, and finally **A**cknowledge which outlines the process in which a client is given an ip address by the DHCP server. In the discover phase, the client machine sends a broadcast to all the other devices asking for the DHCP server. In The offer phase, the DHCP server receives the client's broadcast and sends it an offer message. Once the client machine gets the offer from the DHCP server it sends a DHCP request back to the DHCP server. The DHCP server responds with an acknowledgement and the client machine is given an ip address \([Bhardwaj](https://ipwithease.com/understanding-dora-process-in-dhcp/)\).     

**Relay agent:** A DHCP relay agent is any host that forwards the DHCP packets between client and server, these relay agents don't even have to be on the same physical subnet to work\("[Routing and Bridging...](https://www.cisco.com/c/en/us/td/docs/interfaces_modules/services_modules/ace/v3-00_A2/configuration/rtg_brdg/guide/rtbrgdgd/dhcp.html#:~:text=A%20DHCP%20relay%20agent%20is,on%20the%20same%20physical%20subnet.)"\). DHCP relay agents exist when a large network has a DHCP server on a different subnet, but still allow the DHCP server to communicate with the client machines. As without the relay agent the server and client couldn't communicate on different subnets as DHCP messages are sent in the form of broadcast messages utilizing MAC address to "talk" to the correct machine. The DHCP relay agent is located between the server and client networks\(["Understanding DHCP Relay..."](https://www.netmanias.com/en/post/techdocs/6000/dhcp-network-protocol/understanding-dhcp-relay-agents)\).


**DHCP snooping**  DHCP snooping is a layer 2 security technology that is incorporated in the operating system and network switch and will drop any unacceptable DHCP traffic. DHCP snooping classifies interfaces on a switch as either "trusted" or "untrusted", DHCP offer messages can only be sent from trusted ports. There is a DCHP binding table which stores MAC address, leased ip, lease time, and binding time of a device. This table is updated when in the DHCP acknowledgement phase. DHCP snooping can prevent DHCP spoofing attacks and DHCP Starvation attacks \([Howard](https://community.fs.com/blog/what-is-dhcp-snooping-and-how-it-works.html)\).




*** 

## Securing SSH: 

When connecting to another device through SSH the default settings allows the user to log remotely as root. Which is a security concerned if left the way, so to stop this the PermitRootLogin option in the config file had to be disabled. This stops anyone trying to login through root fail. The steps to configure this on the ad01 machine are shown below. 


1. On ad01 machine log into through PuTTY
2. login with non root account that has admin privilege's 
3. type`sudo -i` 
4. type `sudo vi /etc/ssh/sshd_config`
5. scroll down to where it says `PermitRootLogin` and change from `yes` to `no`
6. close and save file using by typing `:qa`
7. restart ssh server using command `systemctl restart sshd.service`
8. logout of putty by typing 'exit' until PuTTY closes
9. now when trying to sign in as root, it will fail
10. to check the login attempts sign into ssh with another account use `sudo -i` to get higher privileges', and run the command `cat /var/log/secure | grep "not met"` the output will show the failed login attempts to try logging in as root through SSH. 

***

## Linux File Permissions

In Linux file permissions there is the owner, group, and other. Each of these different groups cab be given different permissions. These permissions include read, write, and execute. A single file/directory can have different permissions based on the user, group, and other. 

   

Commands: 
 
To add a user, use the command `useradd NewUser`
 
Remember to create a password for this new user with the command `passwd NewUser`, then type in the desired password

To add a new group use the command `groupadd NewGoup`

To add users to a group use the command `usermod -aG NewUser NewGroup` 

To change a file/directory's group: `chgrp NewGroup File` 

To change a file/directory's owner: `chown NewUser File`

To change the read, write and execute permissions on a file/directory: `chmod [options] File` 
these options can be in the form of octal numbers(0-7) or as characters (r, w, x) below is a table with information of what each octal number and character represent:

|   octal number  |     permissions      |   char  | 
| --------- | -------------------- | ------- |
|    0      |       none           |   ---   |    
|    1      |      execute         |   --x   |    
|    2      |      write           |   -w-   |    
|    3      |   execute and write  |   -wx   |    
|    4      |       read           |   r--   |    
|    5      |  read and execute    |   r-x   |    
|    6      |  read and write      |   rw-   |    
|    7      |all (read, write,execute)|  rwx    | 

Below are examples of chmod:

`chmod 777 File` In this command, the file `File` is having its permissions changed so that the user, the group and everyone else can read, write, and execute this file. 

`chmod u=rw, g=r, o=r File` In this command the file `File` is having its permissions set to that the owner of the file and read and write, the group and others can both read the file. 

`chmod o-rwx File` In this command, the file `File` is having the permissions for other changed so that other can't read, write, or execute this file. 



***
Sources    

Bhardwaj, Rashmi. “Understand Dora Process in DHCP in 2020.” _IP With Ease_, 2 June 2020, 
            
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://ipwithease.com/understanding-dora-process-in-dhcp/.


Howard. “What Is DHCP Snooping and How It Works?” _Blog_, 2 Oct. 2020, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://community.fs.com/blog/what-is-dhcp-snooping-and-how-it-works.html.






“Routing and Bridging Guide VA2(1.0), Cisco ACE Application Control Engine Module - 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Configuring the DHCP Relay [Cisco ACE Application Control Engine Module].” _Cisco_,
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.cisco.com/c/en/us/td/docs/interfaces_modules/services_modules/ace/v3-00_A2/configuration/rtg_brdg/guide/rtbrgdgd/dhcp.html. Accessed 1 Oct. 2020.

“Understanding DHCP Relay Agents.” _Network Manias_, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.netmanias.com/en/?m=view&id=techdocs&no=6000. Accessed 1 Oct. 2020.


***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-3">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-5"> next ➡️  </a>
</p>
