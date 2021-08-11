# Introduction

For this week the main focus was on AppLocker and how to setup different rules to allow or deny applications. First the rules were configured to be in audit only mode for testing. Rules for executables, windows installer, scripts, and packaged app were set first. Next the service Application Identify was started as this is an important service which AppLocker requires running to function properly. The Windows Event logs were checked to make sure there were Applocker logs. With testing finished the rules were enforced. To test that they functioned as expected a new non-admin user was created and applications from portableapps.com were downloaded and tested. Finally after applications were successfully blocked, a folder was created in the downloads folder to allow users to download and run the applications.   

# Video Submission
click the image below, it will go to the video on YouTube
[![This is video on YouTube](https://user-images.githubusercontent.com/61421800/128940117-b3605802-9b2d-413a-908e-ceff5c3d4eaa.PNG)](https://www.youtube.com/watch?v=RjDJIr9ed4c)
[Another link to video submission](https://drive.google.com/file/d/1XTQGhLBBaQTKdVa0rzOOPnz2yln3icdL/view?usp=sharing)

# AppLocker Steps
Below are the steps taken to setup, configure, and test AppLocker.  

## Enabling AppLocker  

AppLocker is the new way for whitelisting applications and it can be viewed in `Local Security Policies`. It is located under the `Application Control Policies` folder. Application control policies can allow for certain applications to be allowed and denied. In an enterprise settings this has to be planned accordingly.

![local-security-policies](https://user-images.githubusercontent.com/61421800/128961080-c7e371c2-abf2-457b-8d3e-2ae720dd51f1.PNG)

## Audit Mode 
In audit mode this will only create logs for any applications, but will not actually block any applications from running. This is good for testing out new policies first to make sure it won't block crucial applications from running. To enable audit mode, in AppLocker select where it says `Configure rule enforcement`. Then make sure Executable rules, Windows Installer rules, Script rules, and Packaged app Rules are all checked but the drop down says `Audit only`.

 ![enable-applocker](https://user-images.githubusercontent.com/61421800/128736401-af027252-e032-41a7-ac06-e7f350bc3670.PNG)

I also originally alos enabled DLL rule connection. This would enforce rules on DLL files. Depending on the specific company, logging DLL files may or maynot be necessary.      

![DLL-selected](https://user-images.githubusercontent.com/61421800/128961143-4d255ccb-eef9-4f3a-a321-e6ce06c48b41.PNG)


After click `apply` then `OK`, 

## Adding Rules 

As of now there are no rules configured to allow/deny anything. First I configured the Executable Rules, Under `AppLocker` Expand the arrow and select `Executable Rules` Then right click in the empty space and select `Create Default Rules`, after it should look like the following screenshot. 

![executable-create-default-rules](https://user-images.githubusercontent.com/61421800/128738222-c3be5a49-18f3-4813-84ef-090fd207606a.PNG)

Then repeat this process for the Windows Installer Rules, the following rules were created as shown in the screenshot.   
![windows-installer-rules-create-default](https://user-images.githubusercontent.com/61421800/128738233-cb4ede6d-8df3-41ff-96be-5e3a88015042.PNG)


Next the default Script rules were created.    
![script-rules-default](https://user-images.githubusercontent.com/61421800/128738229-fc506bb2-5fbb-4c19-a065-09ace485ce6b.PNG)

Finally the default DLL rules were created. 
![DLL-rules-default](https://user-images.githubusercontent.com/61421800/128738237-f3fbdc32-dd3f-414b-b679-9ae3e7fdd228.PNG)


## Enabling Application Identity

Before continuing the service called `Application Identity` needs to be running as AppLocker needs it to function properly. If the service is not running, start it up.

![start-applicaiton-identity-service](https://user-images.githubusercontent.com/61421800/128738986-7ef94bee-a598-408b-8da0-794ef1c5aff3.PNG)

In the previous screenshot note how Application Identity startup type is `manual`. To make it so that the application will run automatically on startup open an admin command prompt and enter the following command. Make sure it gets a success message.

```
sc config AppIDSvc start=auto
```

![sc-cmd](https://user-images.githubusercontent.com/61421800/128962355-28619ffa-ff26-4df6-8ce1-04e15d04d34b.PNG)

## Viewing logs

Now everything should be ready for logs to be generated for AppLocker. I ran FocusWriter then I viewed the logs generated from this action. Open `Event Viewer` then select `Applications and Services Logs` -> `Microsoft` -> `Windows` -> `AppLocker` -> `EXE and DLL`. The following log shows that FocusWriter was allowed to run, if rules were enforced then this application would've been prevented from running.

![event-viewer-focus-writer-allowed](https://user-images.githubusercontent.com/61421800/128741578-f5990acb-0d07-4fa7-97b8-c3969247e7f5.PNG)

At this point I decided to stop DLL rules. There were too many logs and I didn't really need to log them for my particular system, I went back to the Local Security Policy and under DLL rules, I selected all the rules and selected delete.

## Enforcing rules

Now to enforce finally the AppLocker rules, go to AppLocker and configure, this time change everything from Audit only to Enforce rules. Then restart computer as there was a policy changed.

![enforce-rules](https://user-images.githubusercontent.com/61421800/128741995-3f229238-6ba7-4a52-9198-4602c1cacc32.PNG)

After logging back in the policy has been enforced, but when trying to select the start menu or magnifying glass, it stopped working. This is because the Packaged app Rules were not set. To fix this, right click the windows start menu and select `run` and type in `secpol.msc` and press enter. This should bring up the local security policies.

![run-menu](https://user-images.githubusercontent.com/61421800/128743103-9faf3b0e-5531-439d-8a25-a76b899deb11.PNG)

Go Under `AppLocker` -> `Packaged app Rules` -> right-click -> `Create Default Rules`, a few moments later the rule has been updated and there is no need to restart the computer as it happens dynamically now. 

![package-app-rules-defualt](https://user-images.githubusercontent.com/61421800/128743818-ece7c74d-49f4-4baf-8e04-f8c67016ee8d.PNG)


## More testing with a new user
Next I tested how the new rules functioned, but I needed to create an normal user with no elevated privileges. To create a new user on the command prompt run the following command

```
net user newuser * /ADD
```

![new-user-created](https://user-images.githubusercontent.com/61421800/128963507-2d1e0c52-8264-497c-b1cc-445821bcd805.PNG)

After switch to the newuser and login. To test if AppLocker is restricting properly, I went to portableapps.com and downloaded notepad++. When I try to run the installer it will not allow it and there is an error message which pops up. This is a good sign as it means applications are successfully being blocked from running. 

![notepad-blocked](https://user-images.githubusercontent.com/61421800/128745985-e5c20a9c-d75c-402e-82c0-92887deb7f99.PNG)

## Allowing applications to run

To allow users to install and run applications such as portable notepad++ create a new folder somewhere. I created mine under the Downloads folder called Apps. Next I created a new rule set to allow Everyone on a path. I set the path to C:\Users\*\Downloads\Apps\*, and set no exceptions. 

![allow-apps-rule-added](https://user-images.githubusercontent.com/61421800/128747173-93d8eb81-6cab-4bf4-8558-72caedbc7079.PNG)

Now when I switched back to the newuser I moved the notepad++ installer to the `Apps` folder. Now the application is able to be run successfully. 

![installer-ran](https://user-images.githubusercontent.com/61421800/128747503-751b69fa-b90f-44a9-94a2-4b0863345434.PNG)

## Event Viewer Continued

AFter the application was successfully blocked, then allowed I checked what the Event logs looked like. This first screenshot shows portable notepad++ was blocked and resulted in an error.

![notepad-blocked-event-viewer](https://user-images.githubusercontent.com/61421800/128748478-eb3d87f3-fc27-4cfe-81e1-c4d7d4155690.PNG)

After the rule to allow the event logs show the application was allowed to run.
![notepad-allowed-event-viewer](https://user-images.githubusercontent.com/61421800/128748461-612ef323-cf98-459a-8848-4dd94b61ee5a.PNG)