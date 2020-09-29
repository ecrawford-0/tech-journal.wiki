# Overview:

## Lab notes:



*** 




Securing SSH
1. On ad01 machine log into through PuTTY
2. login 
3. type`sudo -i` 
4. type `sudo vi /etc/ssh/sshd_config`
5. scroll down to where it says `PermitRootLogin` and change from `yes` to `no`
6. close and save file using by typing `:qa`
7. restart ssh server using command `sudo systemctl restart sshd.service`
8. logout of putty by typing 'exit' until PuTTY closes
9. now when trying to sign in as root, it will fail
10. to check the login attempts sign into ssh with another account use `sudo -i` to get higher privileges', and run the command `cat /var/log/secure | grep "not met"` the output will show the failed login attempts to try logging in as root through SSH. 

Linux File Permissions 