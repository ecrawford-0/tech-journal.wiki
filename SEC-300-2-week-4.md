## need to do
- mention how DLLs may or maynot need to be logged or not, as logging them can be quite noisy, followed video and DLL logging was disabled. 

# Introduction
For this week the main focus was on AppLocker and how to setup different rules to allow or deny applications. First the rules were configured to be in audit only mode for testing. Rules for executables, windows installer, scripts, and packaged app were set first. Next the service Application Identify was started as this is an important service which AppLocker requires running to function properly. The Windows Event logs were checked to make sure there were Applocker logs. With testing finished the rules were enforced. To test that they functioned as expected a new non-admin user was created and applications from portableapps.com were downloaded and tested. Finally after applications were successfully blocked, a folder was created in the downloads folder to allow users to download and run the applications.   

# Video Submission
click the image below, it will go to the video on YouTube
[![This is video on YouTube](https://user-images.githubusercontent.com/61421800/128940117-b3605802-9b2d-413a-908e-ceff5c3d4eaa.PNG)](https://www.youtube.com/watch?v=RjDJIr9ed4c)
[Another link to video submission](https://drive.google.com/file/d/1XTQGhLBBaQTKdVa0rzOOPnz2yln3icdL/view?usp=sharing)

# AppLocker Steps
Below are the steps taken to setup, configure, and test AppLocker.  

## Enabling AppLocker  


AppLocker is the new way for whitelisting applications and it can be viewed in `Local Security Policies`.
app whitelisting 
go to local security policy editor -> 2 options
-software restrictions policy (this is older)
- or Application Control policies  (this is newer)
Under Application Control Policies select App locker

Application control policies can allow for certain applications to be allowed and denied. In an enterprise settings this has to be planned accordingly
to enable applocker Under Application Control Policies select AppLocker, then click configure rule enforcement. Check each box, but make sure the dropdown says `Audit only`. Then on the Advanced tab depending on organizational policies 

![enable-applocker](https://user-images.githubusercontent.com/61421800/128736401-af027252-e032-41a7-ac06-e7f350bc3670.PNG)


after click apply and done. There are sill no rules configured as of now. First configure the Executable Rules, right-click and click create default rules, do this for all the settings  
![executable-create-default-rules](https://user-images.githubusercontent.com/61421800/128738222-c3be5a49-18f3-4813-84ef-090fd207606a.PNG)
![script-rules-default](https://user-images.githubusercontent.com/61421800/128738229-fc506bb2-5fbb-4c19-a065-09ace485ce6b.PNG)
![windows-installer-rules-create-default](https://user-images.githubusercontent.com/61421800/128738233-cb4ede6d-8df3-41ff-96be-5e3a88015042.PNG)
![DLL-rules-default](https://user-images.githubusercontent.com/61421800/128738237-f3fbdc32-dd3f-414b-b679-9ae3e7fdd228.PNG)

Now policies are enabled, and everything is being audited but not actually blocking applications. Go to services and make sure Application Identity is running otherwise this will not work.

![start-applicaiton-identity-service](https://user-images.githubusercontent.com/61421800/128738986-7ef94bee-a598-408b-8da0-794ef1c5aff3.PNG)

To make it so that the application will run automatically on startup open an admin command prompt and enter the following command. Make sure it gets a success message.
```
sc config AppIDSvc start=auto
```

Now go to event viewer, this is where events can be viewed. After running FocusWriter, it was allowed to run and logged in the windows events
![event-viewer-focus-writer-allowed](https://user-images.githubusercontent.com/61421800/128741578-f5990acb-0d07-4fa7-97b8-c3969247e7f5.PNG)


## Enforcing rules

Now to enforce the rules, go to AppLocker and configure, this time change everything from Audit only to Enforce rules. Then restart computer as there was a policy changed.

![enforce-rules](https://user-images.githubusercontent.com/61421800/128741995-3f229238-6ba7-4a52-9198-4602c1cacc32.PNG)


After logging back in the policy has been enforced, but hitting the start menu or magnifying glass currently don't work. This is because the Packaged app Rules were not set. To fix this, right click the windows start menu and select `run` and type in `secpol.msc` and press enter. This should bring up the local security polices.
![run-menu](https://user-images.githubusercontent.com/61421800/128743103-9faf3b0e-5531-439d-8a25-a76b899deb11.PNG)

Go Under AppLocker -> Packaged app Rules -> right-click -> Create Default Rules, a few moments later the rule has been updated and there is no need to restart the computer as it happens dynamically now. 

![package-app-rules-defualt](https://user-images.githubusercontent.com/61421800/128743818-ece7c74d-49f4-4baf-8e04-f8c67016ee8d.PNG)


## Creating a new User via command
To create a new user on the command prompt run the following command
```
net user newuser * /ADD
```

![package-app-rules-defualt](https://user-images.githubusercontent.com/61421800/128743818-ece7c74d-49f4-4baf-8e04-f8c67016ee8d.PNG)

After switch to the newuser and login. To test if AppLocker is restricting properly, I went to portableapps.com and downloaded notepad++, but when I try to run the installer it will not allow it and there is an error message which pops up.

![notepad-blocked](https://user-images.githubusercontent.com/61421800/128745985-e5c20a9c-d75c-402e-82c0-92887deb7f99.PNG)

To allow users to install and run applications such as portable notpad++ create a new folder somewhere. I created mine under the Downloads folder called Apps. Create a new rule set to allow Everyone on a path. I set the path to C:\Users\*\Downloads\Apps\*, and set no exceptions. 

![allow-apps-rule-added](https://user-images.githubusercontent.com/61421800/128747173-93d8eb81-6cab-4bf4-8558-72caedbc7079.PNG)

Now switching back to new user, move the notepad++ installer to the `Apps` folder, and the application should run be able to run successfully. 

![installer-ran](https://user-images.githubusercontent.com/61421800/128747503-751b69fa-b90f-44a9-94a2-4b0863345434.PNG)

## Looking at the Event viewer

This first screenshot shows portable notepad++ was blocked and resulted in an error.
![notepad-blocked-event-viewer](https://user-images.githubusercontent.com/61421800/128748478-eb3d87f3-fc27-4cfe-81e1-c4d7d4155690.PNG)

After the rule to allow the event logs show the application was allowed to run.
![notepad-allowed-event-viewer](https://user-images.githubusercontent.com/61421800/128748461-612ef323-cf98-459a-8848-4dd94b61ee5a.PNG)