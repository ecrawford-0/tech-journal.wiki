# Overview:
In this week the main focus was on everything related DNS and Active Directory. There For the lab, a domain name server was set up on one of the machines, ad01. 

## Lab notes:
In the lab the computer ad01 was configured as the server which would run Active directory. First ad01 had its ip addres, gateway, dns, and subnet mask configured it was connected to the LAN. Next ad01 could enable Active Directory Domain Services via the Server Manager app, which came installed on the machine by default. Once that was setup and ready to go, ad01 needed to be promoted so that it would become the primary domain controller for my domain, which was \EMILY for my case. The first forest is created at this point, and some DNS records are created. The reverse primary lookup for all ip addresses on the 10.0.4.0/24 network is set, which returns the name of a device's ip address. Then the forward lookup zone can be created which returns the ip address of a device's name. Next two accounts were created under the \EMILY domain an admin account, and a basic user account without admin privileges. Lastly wk0s was added to the /EMILY.local domain after changing its DNS to ad01's ip address, and changing wks01s domain from local to EMILY. The end product of this entire lab is the EMILY.local domain was created with two accounts, wks01 was added to the domain and can log in with either accounts. 
   
 
new config from last week and changes

**Virtual Machine Interface Configuration**
| Virtual machine name  | Network Adapter 1 |   IP address |  Gateway   | DNS          | Subnet mask |
| --------------------  | ----------------- |-----------   | -----------|------------- | ----------  |
|     ad01              |   LAN             | 10.0.5.**5**     |  10.0.5.2  |  10.0.5.2    | 255.255.255.0 |
|     wks01              |   LAN             | 10.0.5.100   |  10.0.5.2  |  10.0.0.**5**    | 255.255.255.0 |


***
## Interesting tech terms and more:

DNS forests:

Sources:

