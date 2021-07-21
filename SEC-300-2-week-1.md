# Introduction

For this first week focused on some various ways to secure linux accounts when creating accounts with the `useradd` command. The steps covered include turning on password and account expire dates, which are not enabled by default. Next is to change the file permissions of the user's home directory so only the user can view their home directory. Next step was changing password policies and locking down ssh access as well using tcp wrapper.

## [Link to video submission on google drive](https://drive.google.com/file/d/1DQUMY1iTzkoknZqeMuVUmNK2Xcohsnza/view?usp=sharing)



# Hardening
The below steps show how each control was used to harden the linux accounts 
## locking down home directory
One way to lock a user account is to change the user's home directory permissions. By default when creating a new user the permissions allow for the other group, which is any other non-root user to view any user's home directory. This can be a small violation of confidentiality and is not very desirable. 

To change this the chmod command can be used to edit the permissions. To change it so that only the user can view their own home directory use the command
```
chmod 700 /home/temp
```
Now if a non-root user attempts to view the user `temp`'s directory they will receive a permission denied 

![chmod-exmaple](https://user-images.githubusercontent.com/61421800/126419400-9553f08f-8399-4f8d-8720-d4e0ef7e5204.PNG)

## enabling password/account expire dates
First to check password settings with the command
```
chage -l temp
```
There are several fields
- Last password change: this is the date of when the password was changed last 
- Password expires: this is the date in which the password will expire
- Password inactive: this is the date in which the password will become inactive, and will not work when logging in. By default this date is not set. 
- Account expires: this is the date when an account expires and can't be logged in at all. This is good for temporary accounts, or accounts to employees who are expected to leave the company for some reason. 
- Minimum number of days between password change: amount of days that needs to pass before a user can change their password again. 
- Maximum number of days between password change: How many days a user can go without changing their password        
- Number of days of warning before password expires: How many days prior to password expiring for a warning to alert user to change their password. 

To change the values for minimum number of days between password change, maximum number of days between password change, and Number of days of warning before password expires, the file at `/etc/login.defs` needs to be edited with root. In the file for password aging controls, `PASS_MAX_DAYS`, `PASS_MIN_DAYS`, and `PASS_WARN_AGE` need to be changed to similar values to the screenshot below. 

![login-defs](https://user-images.githubusercontent.com/61421800/126258680-42a66fe6-9424-43bf-865e-a261e115f0cf.PNG)  
After making these changes reboot system. After edit the file located in `/etc/default/useradd`. Uncomment where it says `INACTIVE`, and set its value to 0, so that the day the password expires the account will be permanently disabled. This enables the settings for password expires and password inactive. In this file the shell and skeleton directory can also be specified so it doesn't need to be when creating the account as well.

![default-useradd-change](https://user-images.githubusercontent.com/61421800/126421599-fe4a9dba-9916-4779-9924-c83f03f8f911.PNG)

Finally to make the account expire use the -E flag of the chage command to specify the expiration date to be when the password expires.  
```
chage -E 2021-10-17 temp
```


The following screenshot is what all the chage settings look for the user `temp`

![chage-temp](https://user-images.githubusercontent.com/61421800/126419716-8a1fac6f-d565-485f-99b0-29ca59984e83.PNG)


For any accounts created prior to setting up the account expiration such as the account `testuser`, run the following command
```
chage -I 0 testuser
```

 
## enforcing password complexity and account lockouts
To enforce password complexity requirements libpam-pwquality and cracklib libraries are used. They can be installed with the command
```
sudo apt-get -y install libpam-pwquality cracklib-runtime
```
pam manages linux logins, and cracklib is used for testing password strength. Before editing any of the pam files make a copy 
```
cp /etc/pam.d/common-password /root/comon-password.orig
```

After edit the file. On the line where it says `pam_pwquality.so retry=3` add fields such as minimum password length, inclusion of at least one uppercase, lowercase, number, and special character. Also exclude a password which contains the username or home directory. Blow is a screenshot of the file. 

![pam-d-common-password](https://user-images.githubusercontent.com/61421800/126421441-61bf4238-d6ff-420c-8a78-957cc462274f.PNG)

Here is an explanation of  what some of the fields mean  .
- `minlen=8`: this means the password needs to be at least 8 characters. 
- `retry=3`: this means that after 3 failed attempts, it will drop the connection.
- `maxrepeat=3`: this means that there can only be 3 repeating characters in the password.
- `ucredit=-1`: this means there needs to be at least one uppercase letter in the password. 
- `lcredit=-1`: this means there needs to be at least one lowercase letter in the password.
- `dcredit=-1`: this means there needs to be at least one digit in the password.
- `ocredit=-1`: this means there needs to be at least one special character in the password.
- `geocoscheck=1`: this means the password can't contain the home directory or username in the password.
- `reject_username`this rejects any passwords which contain the username. 
- `enforce_for_root`: this enables all of these password requirements for the root user. 

After editing the file, double check their are not any syntax errors before saving. Then try to set a user's password. If there is any error when running the `passwd` command look at the `/var/log/auth.log` to check for errors. The file can be searched with grep for the term "broken"
```
grep broken /var/log/auth.log
```

Now to test the new password complexity requirements try set the password of a user. Try entering some bad passwords to make sure all the fields are properly checking the password requirements. In the screenshot below I am testing some bad passwords for the `temp` account first before entering the good password. 

![default-useradd-change](https://user-images.githubusercontent.com/61421800/126422079-56c7147a-886c-449e-a900-473e1bc6ccb6.PNG)

Next the `/etc/pam.d/common-auth` file needs to be edited. Make sure to also make a backup of this file as well. Add pam_tally to the file before the other modules. Add the lines
```
auth    required                        pam_tally2.so onerror=fail deny=5 unlock_time=600 audit
```
![common-auth](https://user-images.githubusercontent.com/61421800/126421311-33dd0ce5-3628-4ec7-af0d-aef4d0de0375.PNG)

This change will keep track of failed logins and will lock the account for 600 seconds, or 10 minutes after there are five failed login attempts. Even after the account is locked out it will still maintain a tally list.
The following command is used to view the login attempts

```
pam_tally2 -u temp
```
To reset the tally use the following command:
```
pam_tally2 -u temp --reset
```

![pam_tally_reset_and_tallying](https://user-images.githubusercontent.com/61421800/126419283-657dde7d-88f0-427f-83d9-5391d4ee34a7.PNG)


These failed logins can also be viewed in the `/var/log/auth.log` file as well. Grep for the keyword `tally2` 

![var_log_pam_tally](https://user-images.githubusercontent.com/61421800/126420854-cba392ef-9caf-4bbb-aedb-2a7b3239504f.PNG)

## using tcp wrapper to block ip addresses attempting to connect via ssh
TCP wrappers can be used to check incoming connections to a service, and if an ip is not allowed, the entire connection will be dropped. This can be very helpful for stopping brute force attacks. First `binutils` is installed to utilize the strings command.
```
apt install binutils
```
Then the sshd file is read to make sure it is compatible with tcp wrapper. In the screenshot below, it shows that the service is compatible.

![lib-wrap](https://user-images.githubusercontent.com/61421800/126396407-bdebdc7b-0539-40b6-a4fb-144c9efea1d3.PNG)
 
After the `/etc/hosts.allow` file is edited. An ip address is defined. In the screenshot this range is from `192.168.1.2` to `192.168.1.20`. After my host machine's ip address is defined.

![hosts-allow](https://user-images.githubusercontent.com/61421800/126396847-30720998-fee8-4768-9610-ca9c65a9c9e1.PNG)

Next the `/etc/hosts.deny` file is defined.
In the file enter 
```
ALL: ALL
```
![hosts-deny](https://user-images.githubusercontent.com/61421800/126397125-2d94fbd2-c54c-4231-9a64-e7da2d6d1316.PNG)

This is block the connection of all ip addresses not defined in the `/etc/hosts.allow` file. To test this new control try to ssh to the machine from itself. The connection will refuse as the local address is not defined in the `/etc/hosts.allow` file. This failed connection can be viewed in the `/var/auth.log` file, grep for the term `refused connect from` 

![var_log_refused_to_connect](https://user-images.githubusercontent.com/61421800/126397624-459b914a-65a7-4af8-b2ab-5b0b7aa49da9.PNG)

# Other helpful information
## using skeleton directories
A skeleton directory can be configured to have certain default files and directories for an account. When using the useradd command use the `-k` flag. Then specify the directory. Observe the following command below. First the skeleton directory is created at /etc/skel. Inside there are three directories which are Pictures, Documents and Downloads. In the next Line the useradd command is ran to create the new user called `test`. The skeleton directory is specified to /etc/skel. So when the account is created it will have all the directories specified from the skeleton directory. 

```
mkdir /etc/skel/{Pictures,Documents,Downloads}
useradd -m -d /home/test/ -k /etc/skel/ test
```
![skel-file-in-action](https://user-images.githubusercontent.com/61421800/126256923-3c755cc8-266b-4c58-83c3-991dfef1dd5f.PNG)

Skeleton directories can be very useful when deploying many accounts to make sure they all have necessary files and folders when created. 
 
## setting up login banners
A login banner can be very helpful for notifying users that their activity is being monitored and logged in some way and tell other useful information. First edie the file `/etc/issue.net` edit the file so it has an appropriate message

![issue-net](https://user-images.githubusercontent.com/61421800/126259814-188c4753-4240-4cde-a7da-8a9f9caa2fa5.PNG)

Next edit the `/etc/ssh/sshd_config` file, add the path for the Banner. 

![adding Banner](https://user-images.githubusercontent.com/61421800/126421115-7463a06c-0f07-42cc-b608-a999a112b0d0.PNG)

After reload ssh 
```
/etc/init.d/ssh reload
```

Then whenever a user tries to login in via a ssh connection, the message will be shown before the user event logs in. 

![banner-message](https://user-images.githubusercontent.com/61421800/126260135-503a4ea3-29a4-4d98-844b-0cfffd066609.PNG)

