# Overview:
This week was about DHCP and configuring the dhcp01, SSH and how to make it more secure, and Linux file permissions. 

## Lab notes:

[test](https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-4#Securing-SSH)

*** 




## Securing SSH: 

When connecting to another device through SSH the default settings allows the user to log remotely as root. Which is a security concerned if left the way, so to stop this the PermitRootLogin option in the config file had to be disabled. This stops anyone trying to login through root fail. The steps to congifure this on the ad01 machine are shown below. 


1. On ad01 machine log into through PuTTY
2. login with non root account that has admin privilege's 
3. type`sudo -i` 
4. type `sudo vi /etc/ssh/sshd_config`
5. scroll down to where it says `PermitRootLogin` and change from `yes` to `no`
6. close and save file using by typing `:qa`
7. restart ssh server using command `sudo systemctl restart sshd.service`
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
ex:`chmod u-x, g+rw, o-rwx NewFile` In this command it it adding read and write permissons for the group while removing read, write, and execute privilege's for others.  [FINISH THIS]



