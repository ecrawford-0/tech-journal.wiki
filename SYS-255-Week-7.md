# Overview:
In this week, I added  
## Lab notes:

## How to use Group polices to map S:\ drive to \\FS01-emily\Sales:
1. On ad02, open Group Policy Management.
2. Go to the SYS 255 OU and create GPO and give it a name such as Map Sales Drives.
3. For security filtering add the Sales-User Group and Domain Computers, remove authenticated users. This is shown in screenshot below:
<img src="https://user-images.githubusercontent.com/61421800/96652637-56629e80-1305-11eb-8f8a-154787ceb618.PNG" width="800" >


4. Next, right-click on policy to edit
5. Under User Configuration -> Preferences -> Windows Settings -> right-click Drive Maps -> New -> Mapped Drive
![](https://user-images.githubusercontent.com/61421800/96648566-86a63f00-12fd-11eb-8804-6b895c79b627.PNG)

6. On **General** tab, set location to \\FS01-emily\Sales, drive letter to S, and make sure Reconnect is checked. 

7. On the **Common** tab, check "Item-level targeting"

![](https://user-images.githubusercontent.com/61421800/96648800-e7ce1280-12fd-11eb-8790-e3eafc13b6e1.PNG) ![](https://user-images.githubusercontent.com/61421800/96649003-47c4b900-12fe-11eb-8c1b-2545457cacca.PNG)


7. Click targeting, add new item, select security group, add Sales-Users, then press OK.
![](https://user-images.githubusercontent.com/61421800/96649291-d9ccc180-12fe-11eb-8e79-196ec79c1d78.PNG)

8. On wks01, log on as a user belonging to the Sales-User Group,if everything worked, the mapped drive should appear in the Network Locations, if not run the command `gpupdate /force` 

<img src="https://user-images.githubusercontent.com/61421800/96650066-2cf34400-1300-11eb-8dfc-1f4966604cd9.PNG" width="500" >

***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-5">⬅️  previous </a>
</p>

<p align="right">
    <a href="#"> next ➡️  </a>
</p>
