**note to self, still need to show password complexity example** 


# Introduction

For this first week focused on some various ways to secure linux accounts when creating accounts with the `useradd` command. The steps covered include turning on password and account expire dates, which are not enabled by default. Next is to change the file permissions of the user's home directory so only the user can view their home directory. Next step was changing password policies and locking down ssh access as well using tcp wrapper.

## This week's video submission
TBD
# Hardening
The below steps show how each control was used to harden the linux accounts 
## locking down home directory
One way to lock a user account is to change the user's home directory permissions. By default when creating a new user the permissions allow for the other group, which is any other non-root user to view any user's home directory. This can be a small violation of confidentiality and is not very desirable. 

To change this the chmod command can be used to edit the permissions. To change it so that only the user can view their own home directory use the command
```
chmod 700 /home/test
```
Now if a non-root user attempts to view the user `test`'s directory they will receive a permission denied 

![chmod-exmaple](https://user-images.githubusercontent.com/61421800/126257243-13f82834-7cd8-4d7e-bea5-d475b2077a94.PNG)

## enabling password/account expire dates
First to check password settings with the command
```
chage -l test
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

![default-useradd-change](https://user-images.githubusercontent.com/61421800/126259072-ab9e611a-4a1e-439e-8b3d-cc810f02900e.PNG)

Finally to make the account expire use the -E flag of the chage command to specify the expiration date to be when the password expires.  
```
chage -E 2021-10-18 test
```

The following screenshot is what all the chage settings look for the user `test`

![chage-test](https://user-images.githubusercontent.com/61421800/126265285-e155e7e7-c6e6-4745-ae10-2f02950e8f2a.PNG)## 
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

![pam-d-common-password](https://user-images.githubusercontent.com/61421800/126260562-bc011a7a-3eff-4932-9ebf-b0bd61929108.PNG)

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

Next the `/etc/pam.d/common-auth` file needs to be edited. Make sure to also make a backup of this file as well. Add pam_tally to the file before the other modules. Add the lines
```
auth    required                        pam_tally2.so onerror=fail deny=5 unlock_time=600 audit
```

![common-auth](https://user-images.githubusercontent.com/61421800/126262141-99e24083-d11b-4650-95f5-b32ee2fc4aff.PNG)

This change will keep track of failed logins and will lock the account for 600 seconds, or 10 minutes after there are five failed login attempts. Even after the account is locked out it will still maintain a tally list.
The following command is used to view the login attempts

```
pam_tally2 -u test
```
![pam_tally_tally](https://user-images.githubusercontent.com/61421800/126263543-ff97cac7-67e9-4768-94f9-367b18b7ab1d.PNG)

To reset the tally use the following command:
```
pam_tally2 -u test --reset
```
![pam_tally_reset](https://user-images.githubusercontent.com/61421800/126263614-c0d10129-3b57-440a-bd97-2912167ec774.PNG)

These failed logins can also be viewed in the `/var/log/auth.log` file as well. Grep for the keyword `tally2` 

![var_log_pam_tally](https://user-images.githubusercontent.com/61421800/126263508-7f2fe0c1-0f40-4df9-8c8d-85d696e06762.PNG)
## using tcp wrapper

TBD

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

![adding Banner](https://user-images.githubusercontent.com/61421800/126260001-6b69dbdc-59e6-4fb8-906e-a08c40d303fb.PNG)

After reload ssh 
```
/etc/init.d/ssh reload
```

Then whenever a user tries to login in via a ssh connection, the message will be shown before the user even logs in. 

![banner-message](https://user-images.githubusercontent.com/61421800/126260135-503a4ea3-29a4-4d98-844b-0cfffd066609.PNG)

