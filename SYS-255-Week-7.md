# Overview:

![](https://user-images.githubusercontent.com/61421800/95274159-1256a080-0813-11eb-8fbd-8064fd572f5d.png)
## Lab notes:

How to use Group polices to map S:\ drive to \\FS01-emily\Sales:
1. on ad02, open group policy management
2. go to the SYS 255 OU and create GPO and give it a name
3. right-click on policy and hit edit 
4. Go under User Configuration -> Preferences -> Windows Settings -> right-click Drive Maps -> New -> Mapped Drive

5. On General tab:
 - set location to \\FS01-emily\Sales
 - set drive letter to be S:\

6. On Common tab:
 - check "run in logged-on user's security context (user policy option)"
 - check "Item-level targeting"

7. Click targeting
 - add new item, select security group
 - add Sales-Users
 - press OK

8. 








***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-5">⬅️  previous </a>
</p>

<p align="right">
    <a href="#"> next ➡️  </a>
</p>
