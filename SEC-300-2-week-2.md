# Introduction

For the second week there were several topics covered. These include using ufw to block/allow different ip addresses from accessing the machine on different ports. Editing the sudoers file and creating different user and command aliases which limits which commands different users can run. Installing Logwatch to help parse and analyze logs from `/var/log` directory. Then finally utilizing Fail2ban, which was installed and configured to help to mitigate brute force attacks.
 
## [Link to video submission](https://drive.google.com/file/d/1sViBGnI4Jd89Xteop533XDPqY6Rn4H4D/view?usp=sharing) 
### [another link to video submission (in case google drive isn't done processing video)](https://www.dropbox.com/s/8prykdjy9wgwbx6/SEC300-2_crawford_week2.mp4?dl=0)
# Hardening steps
Below are all the hardening steps I took this week. 
## Ufw
Ufw or uncomplicated firewall is a package which helps manage iptables easily. First install the package with the command 
```
sudo apt install ufw -y
```

Next configure ufw to deny incoming traffic, but allow all outgoing traffic run the following commands
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

After allow ssh through with the command
```
sudo ufw allow 22
```

To allow http traffic through port 80 needs to be opened
```
sudo ufw allow 80
```
 
Next enable the firewall with the command 

```
sudo ufw enable
```
To disable a particular ip address from accessing a port use similar syntax to the command below, but change the ip address `192.168.1.33` and the port `80` to the desired ports

```
sudo ufw deny from to 192.168.1.33 to any port 80
```
If the previous command doesn't seem to work it could be because the order of rules is off, so the rule isn't applied. To Fix this delete this rule, then insert the rule at position one with the following command
```
sudo ufw insert 1 deny from 192.168.1.33 to any port 80
```

To check the firewall status use the `status` command, the `verbose` tag can also be very helpful
```
sudo ufw status
sudo ufw status verbose
```
![ufw-status](https://user-images.githubusercontent.com/61421800/127245113-179f9d7a-d95a-475b-95a6-d441a689b11a.PNG)





## logwatch 

Logwatch is a program which can analyze and reports on the logs daily. The reports generated are categorized by the services running on the system. This can be very helpful for any system or security administrator as it can help assist in viewing logs 


First postfix needs to be installed and configured. To install postfix run the command
```
sudo apt install postfix
```
For the configuration I set the general type of mail configuration to `Satellite system`

![postfix-configuration](https://user-images.githubusercontent.com/61421800/127235666-1af91e71-5705-4bce-b8f6-7d1d74106fb1.PNG)

For the System mail name, I simply left it as the hostname of the machine, which in my case was `emilyubuntu`
![postfix-configuration-2](https://user-images.githubusercontent.com/61421800/127234808-1e08cb93-0483-4036-8012-5dfccb125f6e.PNG)

For the SMTP relay host I set it to be `dime.champlain.edu`

![postfix-configuration-3](https://user-images.githubusercontent.com/61421800/127235574-fee48ad7-cf7d-4cb5-b6bd-725690235a13.PNG)

Next enable postfix with the command 
```
sudo systemctl enable postfix
```
Then make sure the service is enabled with the command
```
sudo systemctl start postfix
```
Check that postfix is running with the command. It should say `active` 
```
sudo systemctl status postfix
```

![post-fix-running](https://user-images.githubusercontent.com/61421800/127404539-e3b1abfa-67fb-4f03-ba28-08145ee7618a.PNG)

The configuration file for postfix is located at `/etc/postfix/main.cf`, although I did not need to edit any of the settings After postfix I finally installed logwatch with the following command.
```
sudo apt install logwatch
```
The configuration file for logwatch was located at `/usr/share/logwatch/default.conf/logwatch.conf`. Although in my case I didn't need to edit any of the default settings.

To run logwatch it is very simple as the command is simply
```
logwatch
```

The output will print everything which happened that day including installations, reinstallations, removals, purges, any time the command `su` or `sudo` is used, new users, deleted users, new groups, deleted groups, and other useful information.

 
 
## Using Aliases in sudoers file
Utilizing different aliases in the sudo file can be a powerful tool in limiting what different users can run different commands on different hosts and such. For this lab, the `User_Alias` and `Cmnd_Aliases` were used. Three users are created which are joe, tracey, and linda. 

- Joe will be able to restart the mail server as well as being able to stop, start, and restart the webserver
- Tracy will be able to create new user accounts, modify password policies with `chage`, and change passwords, but not for the root user
- Linda will be able to restart, stop, and start the mail server. 
 
The file located at `/etc/sudoers` was edited to add the different alias names and commands to fulfil the previous bullet points. The screenshot below shows how I edited the file. To view file I uploaded it on github as well located [here](https://github.com/ecrawford-0/tech-journal/blob/master/SEC-300-2/week2/sudoers)

![sudoers-file](https://user-images.githubusercontent.com/61421800/127258752-f4388f7b-50a3-4470-911e-25620614971b.PNG)

Next is to test each user to make sure the sudoers file works correctly.
- The first user I tested with was with joe. See the screenshot below of all the commands which were tested.
![joe-testing](https://user-images.githubusercontent.com/61421800/127261771-db0327a0-7234-4e06-97f4-d4ed5b6ff7ce.PNG)

- The next user I tested was tracy, see the screenshot below of all the commands which were tested.
![tracy-testing](https://user-images.githubusercontent.com/61421800/127261895-fdd28ae4-25e2-4591-8f7c-1281feda9c46.PNG)


- Finally the last user tested was linda, see the screenshot below of all the commands which were tested.
![linda-testing](https://user-images.githubusercontent.com/61421800/127261912-6d9dea6a-a6a9-4cbb-a8fe-afc80b5a182e.PNG)

## Fail2ban
Fail2ban is program which can effectively stop a brute force attack by dropping a connection with an ip querying a system too much. The config file is located in `/etc/fail2ban/jail.conf`. Notice that in the config file, it directs users to not modify the file and instead they should a new config file under `jail.local` or `jail.d\` for this wiki page, I edited the file located under `/etc/fail2ban/jail.d/defaults-debian.conf`. 

![fail2ban-config](https://user-images.githubusercontent.com/61421800/127404623-0a86d182-107e-469e-b074-f43282c569ae.PNG)

After making any changes reload fail2ban with the command 
```
systemctl reload fail2ban
```

The fail2ban logs are located in `/var/logs/fail2ban.log`


## Other useful information

When looking at the /etc/shadow file, all the accounts with an `*` symbol are users which can't be logged in. Also Root should not be able to be logged in. Instead users need to login with another user then use the sudo command to become root. 

The `!` symbol means the account is locked so even if there is a password it can't be logged in. Then lastly, for the users they have the hashed version of their password. 

![etc-shadow](https://user-images.githubusercontent.com/61421800/127242455-4f02f77f-f638-4965-b20f-1ac1b6a4cabb.PNG)



To check for users that do not have passwords run the command below. If everything is good, then there should be no output. If there is some output then it means that there is a user on the system that can be logged in without a password which is not a good thing.  

```
awk -F : '( $2 == "") { print } ' /etc/shadow
```
Luckily on my system there are no users without a password which are not locked. 
![no-user-password-results](https://user-images.githubusercontent.com/61421800/127076608-e6473f4f-a38c-460c-a691-ae64eba0a574.PNG)

Although if I did have a user which had no password and had login capabilitities the following command could be run
```
passwd -l [enter name of user here]
```
Another useful command to check for any user with a user id of 0 is the following
```
awk -F : '( $3 == "0") { print } ' /etc/shadow
```

To see running services run the command on ubuntu machine
```
systemctl list-unit-files --type=service | grep enabled 
```
It is good practice to go through all the running services and disable anything which isn't needed or required by the system.


The following commands lists the listening sockets tcp/udp.

```
ss -tulpn
```

```
lsof -i -n
```

 `ss -tulpn` runs at a lower level, so even if a program is not found with `lsof` it will be able to found when running the `ss -tulpn` command. 
 