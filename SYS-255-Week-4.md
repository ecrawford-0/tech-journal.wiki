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

After saving the file the system control program was used to start the dhcp program using the command `systemctl start dhcp`, after dhcp was enabled using the command `systemctl enable dhcp`. If the config filed were to be changed, dhcp would needed to be restarted using the command `systemctl restart dhcpd`. The next part was to allow dhcp through the firewall permanently. This was accomplished using the command `firewall-cmd --add-service=dhcp --permanent` then reloading using the command `firewall-cmd --reload`.

wks01 was configured to use a dynamic ip address given by dhcp instead of having it set to the static ip address. To view the process of wks01 receiving an ip address from dhcp01 the command `ipconfig /release` is run, and this is releasing the current ip address back into the pool of ip addresses which can be assigned to another device by dhcp. Then the command `ipconfig /all` is run, and this renews the lease and this is when wks01 gets its new ip address. 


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


|   number  |     permissions      |   ref   | 
| --------- | -------------------- | ------- |
|    0      |       none           |   ---   |    
|    1      |      execute         |   --x   |    
|    2      |      write           |   -w-   |    
|    3      |   execute and write  |   -wx   |    
|    4      |       read           |   r--   |    
|    5      |  read and execute    |   r-x   |    
|    6      |  read and write      |   rw-   |    
|    7      |all (read, write,execute)|  rwx    |    

Commands: 
 
To add a user, use the command `useradd NewUser`
 
Remember to create a password for this new user with the command `passwd NewUser`, then type in the desired password

To add a new group use the command `groupadd NewGoup`

To add users to a group use the command `usermod -aG NewUser NewGroup` 

To change a file/directory's group: `chgrp NewGroup File` 

To change a file/directory's owner: `chown NewUser File`

To change the read, write and execute permissions on a file/directory: `chmod [options] File` 
ex:`chmod u-x, g+rw, o-rwx NewFile` In this command it it adding read and write permissons for the group while removing read, write, and execute privilege's for others.  **[FINISH THIS]**



