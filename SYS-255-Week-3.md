# Overview:
In this week the main focus was on Linux and setting up a CentOS machine to the local network with ad01, fw01, and wks01 and logged in remotely from wks01 to dhcp01 over a ssh connection.

## Lab notes:

**Virtual Machine Interface Configuration changes**
| Virtual machine name  | Network Adapter 1 |   IP address |  Gateway   | DNS          | Subnet mask | search domain   |
| --------------------  | ----------------- |-----------   | -----------|------------- | ----------  | ------------    | 
|     dhcp01              |   LAN             | 10.0.5.3    |  10.0.5.2  |  10.0.5.5    | 255.255.255.0 | dchp01-emily | 


### Part 1: configuring dhcp01 ###

The very first step to add dhcp to the local network was to change its network from the SYS-255 WAN to the local. Next dhcp01 can be booted up, but it doesn't even have an ip address. To configure the ip address, gateway, dns, subnet mask, and search domain, I used the nmtui gui. Below are the steps taken to add a static ip on CentOS:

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
11. enter command `systemctl restart network`



### Part 2: remote access into dhcp01 ###




***
## Interesting tech terms and more:


Sources:

