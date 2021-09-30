## Introduction
For this week there was only one activity to exploit the machine called cupcake and eventually gain root access. 


Table of contents:

How you determined the versions of the two services exposed by cupcake
How you dealt with parsing nmap result with nmaptocsv
The techniques you used to invoke remote code execution
The generation of a list of passwords and subsequent ssh bruteforce
Transfer of files using python and wget
Compiling and running a privilege escalation exploit (It can be different than the demo!)




Host discovery 
```
```



## Remote Code Execution 
At this point lots of information about the target was gathered and it was time to start actually exploiting the box.

Then I navigated to the server's web page since port 80 was open. I noticed that there was nothing on the site except it had a link to `server status`

![browser-website](https://user-images.githubusercontent.com/61421800/135364898-0ce9b56e-91af-44a4-b108-b83eea6c913c.PNG)

When clicking on the link it brought up some info on status, although the output looked very similar to command outputs. Plus in the url said `cgi-bin` which provided valuable information for further exploiting. 

![browser-website-cgi-status](https://user-images.githubusercontent.com/61421800/135364895-a0a8fcc7-9423-4a20-9e30-9055c07673fe.PNG)

Doing a quick google search on `cgi-bin vulnerabilities`, revealed something called shellshock which would allow for remote code to be executed on the cupcake machine. With this information in mind nmap was used to exploit the box to find information on the target's kernel version, contents of the `/etc/passwd` file, results of running an `if config` command, and the actual bash script behind the status cgi.

```
sudo nmap -sV 80 --script http-shellshock -script-args uri=/cgi-bin/status 10.0.5.23
```

```
sudo nmap -sV 80 --script http-shellshock -script-args uri=/cgi-bin/status,cmd="echo ; echo ; /usr/bin/whoami
```

