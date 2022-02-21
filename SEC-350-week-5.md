## Introduction
There were two labs this week, in the first lab ssh was setup from mgmt01 to both the firewalls, logs from fw-mgmt was setup, NTP was allowed. In the second lab AD DS was installed on mgmt01, sidecar for graylog was installed to allow winlog beats to be ingested into the stack.

- [Current Network Map](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#current-network-map)
- [Updated fw01 and fw-mgmt configurations](https://github.com/ecrawford-0/tech-journal/tree/master/SEC350/vyos-config/week5) 
- [Allow ssh from mgmt to fw01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#allow-ssh-from-mgmt-to-fw01)
- [Sending test message from fw01 to log01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#sending-test-message-from-fw01-to-log01)
- [Vyos Syslog settings updated](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#sending-test-message-from-fw01-to-log01)
- [Restricting more SSH access](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#restricting-more-ssh-access)
- [Allow NTP through firewall](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#allow-ntp-through-firewall)
- [Sync Time](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#sync-time)
- [AD DS](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#ad-ds)
- [Add DNS via powershell for LAN, MGMT, and DMZ](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#add-dns-records-via-powershell-for-lan-mgmt-and-dmz)
- [Add A records and PTR DNS records](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#add-dns-records-via-powershell-for-lan-mgmt-and-dmz)
- [Sidecar](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#sidecar)
- [Collector configuration](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#collector-configuration)
- [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-5#reflection)




## Current Network map
![image](https://user-images.githubusercontent.com/61421800/154364750-cc819af5-98fa-4edd-88fa-2e3b021399dc.png)

## Allow ssh from mgmt to fw01
This was the rule before tweaking the ssh service on fw01, it would accept ssh connections from all IPs, but could only be sshed in with ssh keys and not password

![image](https://user-images.githubusercontent.com/61421800/153895550-4cf1ed58-865a-41db-b1e6-d0fa8267897e.png)

The service was changed to be the following
```
set service ssh listen-address 172.16.150.2
set service loglevel verbose
```
![image](https://user-images.githubusercontent.com/61421800/153896426-9aca5291-fa2d-4eee-a877-61a5c45c18c2.png)

Then on `mgmt01` it is possible to ssh into the `fw01`

![image](https://user-images.githubusercontent.com/61421800/153896959-53ae5ce4-0a70-40be-bdb0-aad3bada50fa.png)

## Sending test message from fw01 to log01 

After a test message was sent from fw01 to log01 and can be viewed in graylog

The following command was used to send the test message 
```
logger -n 172.16.200.10 -P 1514 -t testfrom fw01 message in a bottle
```
![image](https://user-images.githubusercontent.com/61421800/153897972-ee3544d1-0191-4ddc-933e-11e8d610d271.png)

The message appearing in graylog

![image](https://user-images.githubusercontent.com/61421800/153897907-e88213f5-7741-43df-86dc-2985a1633936.png)

## Vyos Syslog settings updated 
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
## Restricting more SSH access 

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

## Allow NTP through firewall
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

## Sync time

On the mgmt01 the following commands were used to sync the time on an administrator command prompt. 

```
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
net stop w32time
net start w32time
w32tm /resync
w32tm /query /source
```
## AD DS 

After AD DS is installed, the gui can be used for installing which is pretty simple. There was also a powershell script for deployment as well. Previous links to AD DS documentation [here](https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-5#part-2-set-up-dhcp-and-adds) and [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-1/#step-2-ad01-and-setup-of-emilylocal-domain)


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
set firewall name LAN-TO-MGMT rule 30 description "Allow 172.16.150 -172.16.150.100 connection to MGMT"
set firewall name LAN-TO-MGMT rule 30 destination address 172.16.200.11
set firewall name LAN-TO-MGMT rule 30 source address 172.16.150.50-172.16.150.100
```

After join wks01 to the domain
Change the dns server to the mgmt01's IP, then enter a domain admin credentials when prompted, after restart the machine.

## Add DNS Records via powershell for LAN, MGMT, and DMZ
```
Add-DnsServerPrimaryZone -NetworkID "172.16.150.0/24" -ReplicationScope "Domain"
Add-DnsServerPrimaryZone -NetworkID "172.16.50.0/29" -ReplicationScope "Domain"
Add-DnsServerPrimaryZone -NetworkID "172.16.200.0/28" -ReplicationScope "Domain"
```

![image](https://user-images.githubusercontent.com/61421800/154813306-fe646fc0-17ee-41d9-8d8b-5e8d99c434a2.png)

## Add A records and PTR DNS records 

Below are commands to add the A records and PTR records for dns: alternatively the gui can be used. For this way Create the Reverse Lookup Zone first then create the A records. 

- web01
```
Add-DnsServerResourceRecordA -Name "web01" -ZoneName "emily.local" -IPv4Address "172.16.50.3"
Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "0.50.16.172.in-addr.arpa" -PtrDomainName "web01"
```
- fw01(lan interface)
```
Add-DnsServerResourceRecordA -Name "fw01" -ZoneName "emily.local" -IPv4Address "172.16.50.3"
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "150.16.172.in-addr.arpa" -PtrDomainName "fw01"
```
- fw-mgmt(mgmt interface)
```
Add-DnsServerResourceRecordA -Name "fw-mgmt" -ZoneName "emily.local" -IPv4Address "172.16.200.2"
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "0.200.16.172.in-addr.arpa" -PtrDomainName "fw-mgmt"
```

- wks01(A record should already be created)
```
Add-DnsServerResourceRecordA -Name "wks01" -ZoneName "emily.local" -IPv4Address "172.16.150.50"
Add-DnsServerResourceRecordPtr -Name "50" -ZoneName "150.16.172.in-addr.arpa" -PtrDomainName "wks01"
```

- log01
```
Add-DnsServerResourceRecordA -Name "log01" -ZoneName "emily.local" -IPv4Address "172.16.200.10"
Add-DnsServerResourceRecordPtr -Name "10" -ZoneName "0.200.16.172.in-addr.arpa" -PtrDomainName "log01"
```
On log01 the dns server was changed to be mgmt. 

To check that dns was all setup wks01 was used.

![image](https://user-images.githubusercontent.com/61421800/154815559-9c91fb05-a2af-4ebe-a73d-60ff43b07f42.png)

 After a new input was created for winlog beats.

![image](https://user-images.githubusercontent.com/61421800/154815939-40248455-aa66-4dc0-b9f3-5443d23656a0.png)


Then the firewall rule was updated to allow port 5044 tcp. 

```
sudo firewall-cmd --add-port=5044/tcp --permanent
```

![image](https://user-images.githubusercontent.com/61421800/154816209-a48d26c2-52eb-4598-b7d6-968154c4619c.png)

## Sidecar

sidecar is a windows agent that can run on mgmt which communicates with graylog over the winlog input as well as authenticating with an API token.

The token was created 

![image](https://user-images.githubusercontent.com/61421800/154816390-37d0a7aa-f6a4-4484-a00e-011f11ab3960.png)


![image](https://user-images.githubusercontent.com/61421800/154816428-31875c9c-3101-4e8b-9e64-f617932694fe.png)

After sidecar was installed on `mgmt01` from  github
```
wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe
```

Then the following sidecar was run 
```
./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken
```

Then to register and start the service the command was run 
```
cd 'C:\Program Files\Graylog\sidecar\'
./graylog-sidecar.exe -service install
./graylog-sidecar.exe -service start
```

Then if everything went right, on the sidecars overview the token should appear for mgmt01

![image](https://user-images.githubusercontent.com/61421800/154820194-ff94823b-0f0d-47de-a58f-821652d5da1c.png)

## Collector configuration

the following is for the input

![image](https://user-images.githubusercontent.com/61421800/154820411-b2878927-6ee3-4478-bbd6-2386b8d22ff5.png)

Under the Administration tab select the winlogbeat checkbox 

![image](https://user-images.githubusercontent.com/61421800/154820439-9369326a-efe0-4733-8013-36762f189cf6.png)

Then select configure and apply configuration 

![image](https://user-images.githubusercontent.com/61421800/154820479-305b56b9-76f6-4ef5-8a2c-e19cd92e56a9.png)

![image](https://user-images.githubusercontent.com/61421800/154820511-f65b993f-042b-4f05-b254-f1beaee6ecfa.png)

Going back will show there are the window logs from mgmt being sent now 

![image](https://user-images.githubusercontent.com/61421800/154820553-e430f780-4fea-48fe-bb46-5d095da65a65.png)


## Reflection
For the first lab I somehow I missed applying the firewall rules to the zones on `mgmt` and didn't realize until any of the firewall rules weren't being logged, so I added the rules to appropriate zones. 

![image](https://user-images.githubusercontent.com/61421800/154363929-d851dd32-8b9d-42f9-89c5-f154ab0b893b.png)

For the second lab there were a few issues. First was my previous notes from setting up AD/DNS did not include any screenshots. But I luckily I was able to follow what I was doing. Also I had a lot of weird issues trying to setup sidecar for some reason. First the service would not start up because it wouldn't start up in a reasonable amount of time. To fix this issue I uninstalled the Graylog sidecar service and had to re-install it a few times before it didn't throw that particular error. Then After I fixed that issue there was another issue where I would set everything up, and it looked liked it was working but the token wasn't being used and I looked at the sidecar logs and it was giving 401 unauthorized. This told me that the token was incorrect, even though I generated the token several times at this point. I regenerated a new token and it worked that time and I didn't do anything different.   

