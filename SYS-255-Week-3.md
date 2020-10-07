# Overview:
In this week the main focus was on Linux and setting up a CentOS machine to the local network with ad01, fw01, and wks01 and logged in remotely from wks01 to dhcp01 over a ssh connection.

## Lab notes:

**Virtual Machine Interface Configuration changes**
| Virtual machine name  | Network Adapter 1 |   IP address |  Gateway   | DNS          | Subnet mask | search domain   |
| --------------------  | ----------------- |-----------   | -----------|------------- | ----------  | ------------    | 
|     dhcp01              |   LAN             | 10.0.5.3    |  10.0.5.2  |  10.0.5.5    | 255.255.255.0 | dchp01-emily | 



The very first step to add dhcp to the local network was to change its network from the SYS-255 WAN to the local. Next dhcp01 can be booted up, but it doesn't even have an ip address. To configure the ip address, gateway, dns, subnet mask, and search domain, I used the nmtui gui. 

**Below are the steps taken to add a static ip on CentOS:**

1. On the CentOS box login and type `nmtui`. To navigate nmtui, use the arrow keys and tab.
2. Select "edit a connection", select desired connection. 
3. Go down to "IPv4 configuration" and change it from "automatic" to "manual".   
4. Set address to ip address, make sure to add subnet mask following address ex: 10.0.5.3/24
5. For Gateway and DNS server, enter desired ip address 
6. Set search domain to desired domain, or leave blank if there is no search domain.
7. Make sure that there is an "X" under the option "Automatically connect"
8. Scroll to bottom and select "OK" 
9. Select "Back"
10. Select "Quit"
11. Enter command `systemctl restart network`

Next a privileged user is added and the command to do is as follows: 
`usermod -aG wheel DESIRED_USER`

At this point dhcp01 should be able to ping any address outside the network ie google.com, ad01, and fw01. Although wks01 can't ping dhcp01 just by its name as it requires and A record and PTR record added for dhcp01. This is configured via computer ad01 using the DNS manager in the Server Manager application. 

After wks01 can gain remote access to dhcp01 using ssh. To ssh into dhcp01 run the command `ssh DOMAIN_NAME@dhcp01-NAME`, in my case I ran the command `ssh emily@dhcp01-emily`. Once connected commands can be executed.  

*** 
## Useful Linux commands 

`rm`: This command is useful for deleting a single folder, although adding the `-rf` wil force Linux to recursively delete all directories and files of a given path, ex: `rm -rf ~/Desktop/delete_me`. In the command executed it will delete everything inside the delete_me folder including the folder itself.

`tar`: This is a very versatile command and can be used to compress and uncompress a file/directory. The syntax to compress a file would be: `tar -cf compressed_file.tar inputted_file`. The command will create a file called compressed_file.tar which will be placed in the current directory. 

`file`: This command gives information on what file type something is. An example would look like this: `file archive.tar` and the output would be `archive.tar: POSIX tar archive (GNU)`   

`mv`: This command is used to move a file from one location to another or rename a file. To move a file the command would look like this: `mv ~/Desktop/folder1/file1.txt ~/Desktop/folder2/` . To rename a file the syntax would look like this: `~/Desktop/folder1/file1.txt ~/Desktop/folder1/rename.txt` 

`lsblk`: This command lists all connected devices such as hard drives along with the virtual loop back devices.  

`w` This is a simple command which lists the users currently logged into the machine  

***

<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-2">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-4"> next ➡️  </a>
</p>

