## Introduction 

The rsyslog service was configured on `log01` as a syslog server in order to receive  traffic from the different computers on a network. `web01` was the first client to be configured to send its syslogs to `log01` 

- [Initial network interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#initial-network-interface)
- [setup on web01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#setup-of-web01)
- [testing connectivity to web01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#testing-connectivity-to-web01)
- [log01 firewall config](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#log01-firewall-config)

[Week 2 additions](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#week-2-additions)

- [Custom rsyslog drop in file](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog/#custom-rsyslog-drop-in-file) 
- [setup authpriv messages](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#setup-authpriv-messages)
  - [setup on web01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Initial-Setup-of-Syslog#setup-authpriv-on-web01)
  - [setup on fw01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Initial-Setup-of-Syslog#setup-authpriv-on-fw01)
- [reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#week-2-addition-reflections)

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


## Week 2 additions 

Remote logs were segregated into a directory hierarchy based on the host name as well as date. 

### Custom rsyslog drop in file

A new configuration file was downloaded from github that would create this segregated hierarchy. Below is what the configuration file looks like, and this is located in `/etc/rsyslog.d/sec350.conf
```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}
```
This file was created downloaded off github with the following commands
```
cd /etc/rsyslog.d/
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
```
![sec350-conf-file](https://user-images.githubusercontent.com/61421800/151261580-f93d7ed6-647c-4776-8623-ab237d0466f3.jpg)

A test message was then sent from web01 to test that the new config file was working

![deliverable-2](https://user-images.githubusercontent.com/61421800/151261681-e94ad1fe-e47f-487d-bc80-119bd20bf358.jpg)

 
## Setup authpriv messages
 
Next authorization events were also forwarded to the `log01`. This will capture successful/unsuccessful login events.

### setup authpriv on web01

For sending the authpriv messages on web01 the file located at `/etc/rsyslog.d/sec350` was edited and a new line was added
```
authpriv.* @172.16.50.5
```
![auth-priv-changes](https://user-images.githubusercontent.com/61421800/151262137-aa87e5fe-6fd7-4ff0-8c3b-796e2383a88e.jpg)

Then the failed logins will be recorded from web01

![logins-sent-web01](https://user-images.githubusercontent.com/61421800/151264177-d4db040a-5b79-40d5-bc4e-b616ea6afd6d.jpg)

### setup authpriv on fw01

To send the authpriv messages on fw01 the following command was used
```
config 
set system syslog host 172.16.50.5 facility authpriv level info
commit 
save
```

Then the failed logins will be recorded from fw01

![logins-sent](https://user-images.githubusercontent.com/61421800/151264033-c127cc20-71cc-4eed-86b6-f4699b3a41b5.jpg)

### Week 2 addition reflections

For this additional setup with log01 and sending authpriv logs it all went fairly smoothly. Adding chrome remote desktop was very helpful at this point. I did think the script used was very useful and I liked how it organized all the logs. 