### todo:

- add more descriptions to most sections
- make security options look better

# Introduction
For this week the focus changed from hardening linux systems to hardening a windows system. First a password policy was changed to be more strict than the default settings. Next an account lockout policy was also created to lock an account after 5 failed login attempts. After different audit policies were enabled. Next several policies under Local Security Options were set such as a login banner, changing Administrator and Guest names, and disabling usernames when login in, and setting the warning of passwords expiring to 7 days from expiration. The final part of hardening was enabling controlled folder access on Windows Defender.   


# Video Submission

click the image below, it will go to the video on YouTube
[![This is video on YouTube](https://user-images.githubusercontent.com/61421800/128257158-ba17b42b-9dc5-4f32-95fd-4a33fb25c1a2.PNG)](https://youtu.be/wyW71lW-lgg)

[Another link to video submission](https://drive.google.com/file/d/1Ox-VqIQ5dHty7nufaTYZgULrJS5hgqqg/view?usp=sharing)


# Hardening Steps 
Below are all the steps performed to harden the Windows system. 

## Password policy
By default the windows password policy is not very strong, and there is also now account lockout policy enabled by default either. Although it is very easy to change the password policy to make it stronger. 

To view the current password policy run the command
```
net accounts
```
To edit the password policy, in the search bar type 

```
local security policy
```

Change the password policy go under `Account Policies` -> `Account Lockout Policy`.  Below are some password policy options.  
- `24` passwords are remembered
- maximum password age is `180` days
- minimum password age is `14` days
- minimum password length is `12` characters 
- password complexity requirements is `enabled`
- store passwords using reverse encryption is `disabled` 

![password-policies](https://user-images.githubusercontent.com/61421800/128107796-e1b9dbd2-5398-44f9-b383-7a2b45ee3ba5.PNG)


## Account lockout policy 
Having an account lockout policy can also be an important hardening step on a windows machine. With this setting enabled, it will lock an account after so many failed attempts in a row for a certain time period.  

Change the Account lockout policy go under `Account Policies` -> `Account Lockout Policy`. Change the lockout First enabled the threshold from 0 invalid logon attempts to 5 invalid login attempts. Then set the lockout to 15 minutes, if 30 minutes is too long.

![account-lockout-policy](https://user-images.githubusercontent.com/61421800/128121612-bb6122cc-1b0d-462e-b200-b4b7579e7f4a.PNG)


## Audit policy 

Enabling different settings in the audit policy can be useful as this will create log events for different actions. By default nothing is logged, to change the audit policy go under `Local Policies` -> `Audit Policy`. Below are some audit policy options. 

- Audit account logon events `success, failure`
- Audit account management `Success, failure`
- Audit directory service access `depends on company policy`
- Audit logon events `Success, failure`
- Audit object events `depends on company policy`
- Audit policy change `Success, failure`
- Audit privilege use `Success, failure`
- Audit process tracking `depends on company policy`
- Audit system events `depends on company policy`


![audit-policy](https://user-images.githubusercontent.com/61421800/128121687-49bd1c43-2827-418a-83b2-f7265316e495.PNG)

## Security Options 

There are several security options Under the `Local Policies` which have different options to add login banners, change the name of the Administrator account and more. Below are some security options. 

- Interactive logon: Don't display username at sign in `enabled`
- Interactive Logon: Prompt user to change password before expiration `7` days
Next 
- Accounts: Rename administrator account, change the admin account name to something other than Administrator, make this consistent other accounts of the company. 
- Accounts: Rename guest account, change the guest account name to something other than guest, make this consistent other accounts of the company. 
- Interactive logon: Message text for users attempting to log on, add an appropriate banner message for users attempting to log on.
- Interactive logon: Message title for users attempting to log on add an title banner message for users attempting to log on.

![security-options](https://user-images.githubusercontent.com/61421800/128122144-781e8cfc-0424-43ac-ad5e-6231b1b1010c.PNG)

After restart computers to see changes, when logging in the banner should be displayed. 

![login-banner](https://user-images.githubusercontent.com/61421800/128122109-5abfbfbc-93df-4955-b0a3-773e480033b0.PNG)

To check that password policies have been updated change an account's password with an admin terminal with the command, but replace `User` with the name of the account. 
```
net user User *
```
![password-change](https://user-images.githubusercontent.com/61421800/128107637-472568c0-8b87-4b07-ab37-7e5ab89fd4be.PNG)

## Windows Defender

Windows Defender is the default virus and threat protection on Windows devices. Make sure scans are run periodically and that all the default virus & threat protection settings are turned on. The one exception  is `Automatic sample submission` which will automatically send anything acting malicious to Microsoft. This sounds good although proprietary information could also be sent which wouldn't be ideal for a company. If there is something malicious a sample can be manually submitted to Microsoft.

![windows-defender-on](https://user-images.githubusercontent.com/61421800/128115804-fba4d36c-c87e-465f-8328-58929f058107.PNG)

One powerful feature in Windows Defender is controlled folder access. This control can can help protect against ransomware for Windows 10 Enterprise or Windows 10 Pro. This feature is disabled by default, but can be enabled easily by turning the slider from off to on. 

![protected-folders-on](https://user-images.githubusercontent.com/61421800/128115810-b7d9e7dd-a5d1-491d-88e9-225dbe0c3728.PNG)

After enabled, by default the Documents, Pictures, Vidoes, Music, and Favorites folders are added.

![protected-folders](https://user-images.githubusercontent.com/61421800/128115821-15bbe640-3ab1-46de-9ff7-ba9e1cf8616d.PNG)

To test if the folders are protected I used a powershell script which simulates a ransomware attack below. The original script was from [here](https://thomasrayner.ca/using-powershell-to-simulate-a-ransomware-attack/), I modified this to target the Documents folder of account. 

```
$strDir = "C:\Users\User\Documents"
GCI $strDir | Remove-Item -Force
1..200 | % { $strPath = $strDir + $_ + ".txt"; "something" | Out-File $strPath | Out-Null }
Measure-Command { 1..101 | % { $strPath = $strDir + $_ + ".txt"; $strNewPath = $strPath + ".chng"; "changed" | Out-File -Append $strPath; Rename-Item -Path $strPath -NewName $strNewPath } }
```

When this powershell file is executed it will throw many errors in the console view, Virus & threat protection will also have a pop-up notifying that the folder was protected from powershell from making changes to the folder as well. 
![ransomware-attack](https://user-images.githubusercontent.com/61421800/128116993-ae86c97f-a790-4b27-9afb-e568792159fc.PNG)

The history of blocked access to folders can be seen under Windows Security -> Virus & threat protection -> Ransomware protection -> Manage ransomware protection. 

![protection-history](https://user-images.githubusercontent.com/61421800/128118880-50240590-3f9c-4515-b8c8-414dba846be6.PNG)

Protected folders also prevent programs which are not signed my Microsoft from making changes to the protected folders. I installed FocusWriter from [here](https://portableapps.com/apps/office/focuswriter_portable) which is a 3rd party text-editor. Any file created with FocusWriter can't be saved to any of the protected folders. 

![focus-writer-not-allowed](https://user-images.githubusercontent.com/61421800/128255181-a7520fa2-4e86-4adc-bffa-5b38d4bd85e2.PNG)

To allow FocusWriter access to make changes to the protected files it needs to be added as an allowed app.

![focus-writer-allowed](https://user-images.githubusercontent.com/61421800/128255180-01b29eb1-e5c3-43e9-9ff2-94f23f2ce290.PNG)

Now files created with FocusWriter can be saved to protected folders. 

![focus-writer-saved](https://user-images.githubusercontent.com/61421800/128255558-43b29fa0-925f-4bf2-803f-008edbdbbd00.PNG)
