# Introduction
For the second week there were two main topics which include customizing the sudoers file and   

# Link to video submission 

# Hardening steps

## Ufw
Ufw or uncomplicated firewall is a package which helps manage iptables easily. First install the package with the command 
```
sudo apt install ufw -y
```

Next configure ufw to deny incoming traffic by default with the following command
```
sudo ufw default deny incoming
```

```
sudo ufw default allow outgoing
```

```
sudo ufw allow 22
```


```
sudo ufw enable
```

```
sudo ufw status
```


## Fail2ban
Fail2ban is program which can effectively stop a brute force attack by dropping a connection with an ip querying a system too much. The config file is located in `/etc/fail2ban/jail.conf`. Notice that in the config file, it directs users to not modify the file and instead they should a new config file under `jail.local` or `jail.d\` for this wiki page, I edited the file located under `/etc/fail2ban/jail.d/defaults-debian.conf`. 

After making any changes reload fail2ban with the command 
```
systemctl reload fail2ban
```

## Other things to note

When looking at the /etc/shadow file, all the accounts with an `*` symbol are users which can't be logged in. Also Root should not be able to be logged in. Instead users need to login with another user then use the sudo command to become root. 

The `!` symbol means the account is locked so even if there is a password it can't be logged in. 

Then lastly, for the users they have the hashed version of their password. 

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
go through all the running services and disable anything which isn't needed or required by the system.


The following commands lists the listening sockets tcp/udp. 

```
ss -tulpn
```

```
lsof -i -n
```

 