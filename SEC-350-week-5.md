
## Network map
![image](https://user-images.githubusercontent.com/61421800/154364750-cc819af5-98fa-4edd-88fa-2e3b021399dc.png)



This was the rule before tweaking the ssh service, it would accept ssh connections from all IPs, but could only be sshed in with ssh keys and not password

![image](https://user-images.githubusercontent.com/61421800/153895550-4cf1ed58-865a-41db-b1e6-d0fa8267897e.png)

The service was changed to be the following
```
set service ssh listen-address 172.16.150.2
set service loglevel verbose
```
![image](https://user-images.githubusercontent.com/61421800/153896426-9aca5291-fa2d-4eee-a877-61a5c45c18c2.png)

Then on `mgmt01` it is possible to ssh into the `fw01`

![image](https://user-images.githubusercontent.com/61421800/153896959-53ae5ce4-0a70-40be-bdb0-aad3bada50fa.png)

After a test message was sent from fw01 to log01 and can be viewed in graylog

The following command was used to send the test message 
```
logger -n 172.16.200.10 -P 1514 -t testfrom fw01 message in a bottle
```
![image](https://user-images.githubusercontent.com/61421800/153897972-ee3544d1-0191-4ddc-933e-11e8d610d271.png)

The message appearing in graylog

![image](https://user-images.githubusercontent.com/61421800/153897907-e88213f5-7741-43df-86dc-2985a1633936.png)

Next the syslog settings were changed, below is a screenshot of what they looked before

![image](https://user-images.githubusercontent.com/61421800/153898336-f4da186e-77e3-4b05-b8bd-a26412d8c90d.png)

There was the old info when log01 was at `172.166.50.5` this was deleted 
```
delete system syslog host 172.16.50.5
```

Then was changed by adding the following 
```
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
```

Also the ssh functionality from rw01 to web01 has been deleted on the WAN-to-DMZ, if not already deleted and now the ssh connection will fail

![image](https://user-images.githubusercontent.com/61421800/153900837-cf990d3c-078c-4137-80dc-c0fe3e02ee5a.png)

This will be reflected in graylog was well

![image](https://user-images.githubusercontent.com/61421800/153901047-f1e1a45a-77f5-4178-85a8-a5a6f1bd9703.png)

Then on `fw-mgmt` it made it so it would only accept ssh connections on the MGMT interface
```
set service ssh listen-address 172.16.200.2
```
on wks it was attempted to rdp into fw-mgmt

![image](https://user-images.githubusercontent.com/61421800/153903424-dac50472-9dca-4a58-b635-99c784937860.png)

On graylog this will be reflected with a failed login 

![deliverable4](https://user-images.githubusercontent.com/61421800/154365347-176d11de-8869-41d2-943a-3ed02db612f1.jpg)


trying to ssh from mgmt to web01 this will also fail

![image](https://user-images.githubusercontent.com/61421800/154365877-ce68178a-ab4e-4c91-af8d-6fa16a326207.png)

To allow ssh from mgmt to web01 the following commands were used on fw01 
```
set firewall name LAN-TO-DMZ rule 20 action accept
set firewall name LAN-TO-DMZ rule 20 description "Allow mgmt access to web01"
set firewall name LAN-TO-DMZ rule 20 destination address 172.16.50.3
set firewall name LAN-TO-DMZ rule 20 destination port 22
set firewall name LAN-TO-DMZ rule 20 protocol tcp
set firewall name LAN-TO-DMZ rule rule source address 172.16.200.11
```
Then when trying to ssh into the machine it should work

![image](https://user-images.githubusercontent.com/61421800/154367480-629fc136-584b-4e74-8536-c1b2f1019552.png)

Next is to deal with the Network Time Protocol which is something that is currently being denied with the firewall rules. Below is a screenshot of this traffic being denied. It is coming from source IP `172.16.50.3` and destination port of `123/UDP` 

![image](https://user-images.githubusercontent.com/61421800/154368121-1a15d6ae-a0c6-462f-9ee8-b0eb98f6defb.png)

The following firewall rule was added on fw01 for DMZ-TO-WAN
```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "Allow web01 NTP requests"
set firewall name DMZ-to-WAN rule 10 destination port 123
set firewall name DMZ-to-WAN rule 10 protocol udp
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3
```
After the rule for WAN-to-DMZ was added to allow established connections through
```
set firewall name WAN-to-DMZ rule 20 action accept 
set firewall name WAN-to-DMZ rule 20 state established enable
```

After on web01 to check ntp was working the following command was used
```
sudo chronyc sources
```
If there were all 0s, then chronyc may need to be restarted

![image](https://user-images.githubusercontent.com/61421800/154372754-d20c41e3-dcdf-4a94-ad01-f75b2326104b.png)

## Windows Logging

On the mgmt01 the following commands were used to sync the time on an administrator command prompt. 

```
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
net stop w32time
net start w32time
w32tm /resync
w32tm /query /source
```

```
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "emily.local" `
-DomainNetbiosName "EMILY" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

After its possible there will need to be some restarts, this can take some time for everything to change 

Next before joining machines to the domain, the firewall rules need to be updated
```
set firewall name LAN-TO-MGMT rule 30 action accept

```

After join wks01 to the domain
Change the dns server to the mgmt01's IP, then enter a domain admin credentials when prompted, after restart the machine.

## Reflections

Somehow I missed applying the firewall rules to the zones on `mgmt` and didn't realize until any of the firewall rules weren't being logged, so I added the rules to appropriate zones. 

![image](https://user-images.githubusercontent.com/61421800/154363929-d851dd32-8b9d-42f9-89c5-f154ab0b893b.png)
