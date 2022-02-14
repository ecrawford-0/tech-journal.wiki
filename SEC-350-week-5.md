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
