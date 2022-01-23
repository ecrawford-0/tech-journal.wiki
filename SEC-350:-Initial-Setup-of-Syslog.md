## Introduction 

The rsyslog service was configured on `log01` as a syslog server in order to receive  traffic from the different computers on a network. `web01` was the first client to be configured to send its syslogs to `log01` 


###  Initial network interface
Next the machine log01 is setup, for the time being this will be placed on the DMZ, but it will be moved to a segmented part of the network at a later date.


![log-vcenter](https://user-images.githubusercontent.com/61421800/149823824-04aa264f-fffe-4887-932c-b3b4a6bb9700.jpg)

nmtui was used for setting the network connection as well as hostname

![log01-nmtui](https://user-images.githubusercontent.com/61421800/149824980-bcfb70cb-02c8-4307-ae1c-727efd94918e.jpg)

As well the user `emily-crawford` was created as another super user

![emily-crawford](https://user-images.githubusercontent.com/61421800/149824971-73573551-84fc-4c57-a3ab-55dabf50ff51.jpg)

To check network connectivity, was setup correctly `ifconfig` was used and checked as well as sending a ping to `8.8.8.8.8` and `google.com` 

![deliverable5](https://user-images.githubusercontent.com/61421800/149825041-b0f7840f-7b78-41a7-aa3a-9bb9807e97c8.jpg)


### setup of web01
web01 is used as a web server that would host a webpage so apache was installed with the following commands
```
sudo yum install httpd -y
Enable and start the service 
sudo systemctl enable httpd
sudo systemctl start httpd
```

![service-started](https://user-images.githubusercontent.com/61421800/149831525-f3ee3053-51b7-4ab7-89ec-d942355b2881.jpg)

Then http and https was allowed through the firewall with the commands
```
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --reload
```

![firewall-cmd-list-all](https://user-images.githubusercontent.com/61421800/149831528-f501345b-8228-4c6e-a69a-c6ff6b206fd6.jpg)

## Testing connectivity to web01

On another client, rw1 was used to test that the webpage on web01 could be accessed but this machine was on a different network and a static route was added to the `172.16.50.0/29` via the WAN assignment in order to access web01. 
![static-route-added](https://user-images.githubusercontent.com/61421800/149832433-c8c054a3-dece-422d-8afe-3a16efb05628.jpg)

This allows for the webpage on web01 to be accessed from rw1

![deliverable6](https://user-images.githubusercontent.com/61421800/149832435-eebdd76a-ceeb-4435-b778-dc10b2b38ce6.jpg)


### log01 firewall config

Next rsyslog service is configured on log01 which will allow it to receive syslog traffic from fw01 and web01. First the firewall on log01 is edited to allow traffic from port 514 via UDP and tcp 
```
sudo firewall-cmd --add-port=514/udp --permanent
sudo firewall-cmd --add-port=514/tcp --permanent
sudo firewall-cmd --reload
```
![log-firewall-ports-added](https://user-images.githubusercontent.com/61421800/149833591-ebdde094-25f0-467a-9dac-f0af57288474.jpg)

Next the file located in `/etc/rsyslog.conf` was edited so that the following lines were uncommented
 
![rsyslog-conf-edited](https://user-images.githubusercontent.com/61421800/149833890-9d8ea00d-259d-4b60-9e7b-dd13b7f8f15c.jpg)

after the rsyslog service was restarted and then the listening ports were listed out with the two commands
```
sudo systemctl restart rsyslog
netstat -tupan | grep 514
```

![restart-service-listening-ports](https://user-images.githubusercontent.com/61421800/149834240-0e43e1e7-8b2c-481f-9727-d0ef79e1ea8a.jpg)

Then on web01 the following rsyslog config file was created 

![web01-syslog-conf-file-created](https://user-images.githubusercontent.com/61421800/149834591-dd02584f-1d88-4dde-bc0f-0e1bfa5c10a8.jpg)

After rsyslog was restarted and a test message was sent 

![restart-rsyslog-web01](https://user-images.githubusercontent.com/61421800/149834852-9b1afebf-2a60-44fa-b72e-abda15814b22.jpg)


Then the logs should be going through on log01

![deliverable7](https://user-images.githubusercontent.com/61421800/149835769-d971223f-0861-4a9d-8408-146ac758145b.jpg)


