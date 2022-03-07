New network map to follow 

![SEC350-week4 table drawio (3) drawio (1) drawio](https://user-images.githubusercontent.com/61421800/156954545-b619ad13-d547-4db5-98a5-63fc4c8cbc42.png)

- [possible steps to follow](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-assessment-prep/#steps-for-assessment-to-follow) 
  - [edge01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-assessment-prep/#edge01)
  - [dhcp01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-assessment-prep/#dhcp01)
  - [traveler](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-assessment-prep/#traveler)
# Practice

Worked with: 
- fw01-emily (acted as edge)
- jump-emily (tested as both nginx server and dhcp)
- wks01-emily (acted as traveler)

### New Machine roles

- edge01-emily: replaces fw01-emily.  


### Topic to look at

- isc dhcp server config
- dhcp dora to logging  
- passwordless login from windows machine


## Practice Steps

### Install nginx on jump01 as `nginx01-emily`

The machine had its ip changed, and hostname changed

`/etc/netplan/00-installer-config.yaml`

![image](https://user-images.githubusercontent.com/61421800/156018856-068b5cd9-c6f6-4461-baf3-4a43e67430cf.png)

```
sudo netplan apply
```
`/etc/cloud/cloud.cfg`

![image](https://user-images.githubusercontent.com/61421800/156019368-d8f2b835-7b13-46e5-9ebf-991ba081a1c9.png)


change the `/etc/hosts` file as well 

![image](https://user-images.githubusercontent.com/61421800/156019232-d83e23a2-27b8-4cd0-8869-078af69bd0f1.png)

```
sudo hostnamectl set-hostname nginx01-emily
```

A named admin user was created as well
```
sudo adduser emily-crawford
sudo usermod -aG sudo emily-crawford
sudo usermod -aG adm emily-crawford
```

change firewall rules to allow nginx01 through on fw1/edge01 to install nginx
```
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "Allow nginx01 internet connectivity"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.5

set firewall name LAN-TO-DMZ rule 10 description "Allow LAN access to nginx01"
set firewall name LAN-TO-DMZ rule 10 destination address 172.16.50.5

set firewall name LAN-TO-DMZ rule 20 description "Allow mgmt01 access to nginx01"
set firewall name LAN-TO-DMZ rule 20 destination address 172.16.50.5
```
![image](https://user-images.githubusercontent.com/61421800/156025684-f96682fa-2560-4716-8587-0d178ed31ef6.png)
![image](https://user-images.githubusercontent.com/61421800/156028583-be695982-70d6-4d4b-bb05-5f7048a32476.png)

Install the packages now 

```
sudo apt update
sudo apt install nginx -Y
```

check status create a new page 
```
sudo systemctl status nginx
sudo nano /var/www/html/index.html 
sudo systemctl restart nginx
```

![image](https://user-images.githubusercontent.com/61421800/156026992-88493dad-c62b-42d9-897e-0222c674a903.png)


![image](https://user-images.githubusercontent.com/61421800/156475526-61242b05-b763-41d5-a3a2-5df33c1e4c96.png)

Send user,auth, and authpriv log auth to log01/graylog 

![image](https://user-images.githubusercontent.com/61421800/156479505-96217821-7f38-4115-82d2-4eb74d02ec1c.png)

- Make sure mgmt01 can ssh into machine

![image](https://user-images.githubusercontent.com/61421800/156029463-2b9ee4b6-652d-4368-b74c-db502cd2fa80.png)


- Allow ping from nginx server to log01

```
set firewall name LAN-TO-DMZ rule 30 action accept 
set firewall name LAN-TO-DMZ rule 30 description "Allow ping from mgmt -> log01"
set firewall name LAN-TO-DMZ rule 30 destination address 172.16.50.5
set firewall name LAN-TO-DMZ rule 30 protocol icmp
set firewall name LAN-TO-DMZ rule 30 source address 172.16.200.10
```

![image](https://user-images.githubusercontent.com/61421800/156475048-aa25d0cb-a98e-4beb-826e-c2fef65ee771.png)


- todo: bash script for nginx setup? 



###  passwordless login from windows machine
This was done on mgmt01 to web01. The following command was used 
```
ssh-keygen
``` 

![image](https://user-images.githubusercontent.com/61421800/156491724-261c2302-6ef3-436b-984b-93a2acd9b113.png)


Then the public key was uploaded to github 

![image](https://user-images.githubusercontent.com/61421800/156493681-1d0133f5-2f89-4f33-9d29-065b76f966ff.png)


Then stuff for copying the key over to a linux system I modified a [pre-existing bash script](https://github.com/ecrawford-0/tech-journal/blob/master/SEC350/assessment-prep/mgmt01/create-ssh-user.sh) that would create a user that could be logged in via ssh keys. 

![image](https://user-images.githubusercontent.com/61421800/156493295-9ed0fd50-e24c-4a46-af9c-af823ac62125.png)


from mgmt passwordless ssh login to rw01 which worked 

![image](https://user-images.githubusercontent.com/61421800/156492348-ed890d72-0882-481c-a3e1-e97401585dcd.png)



## DHCP server setup

- move to LAN interface
- change IP address 

`/etc/netplan0/00-installer-config.yaml`

![image](https://user-images.githubusercontent.com/61421800/156959638-6f776b37-ef5a-416a-b691-4ea0e05f8fc1.png)

```
sudo netplan apply
```

- change hostname

![image](https://user-images.githubusercontent.com/61421800/156943597-5945574b-2058-4084-8e6f-18f5b4ead73c.png)

![image](https://user-images.githubusercontent.com/61421800/156943619-4f6d45f1-3651-462c-8b1a-6c9c89a022f6.png)

```
sudo hostnamectl set-hostname dhcp01-emily
```

- make named sudo user

```
sudo adduser emily-crawford
sudo usermod -aG sudo emily-crawford
sudo usermod -aG adm emily-crawford
```

### install DHCP 

```
sudo apt install isc-dhcp-server -y
```

edit `/etc/dhcp/dhcpd.conf`

![image](https://user-images.githubusercontent.com/61421800/156946008-f322553a-8942-47f6-9c33-c34819001837.png)

edit `/etc/default/isc-dhcp-server`

![image](https://user-images.githubusercontent.com/61421800/156946088-a1530b32-524d-4e97-b1d8-f99ac4cfec08.png)


After dhcp was setup and running did a test with wks01. The screenshot below is of wks01 network config info before using dhcp 

![image](https://user-images.githubusercontent.com/61421800/156946630-7277e753-9fff-434b-8050-a8b2d008bf1c.png)

Then after 

![image](https://user-images.githubusercontent.com/61421800/156953221-0f8328c3-aac6-413c-8504-87925daff46f.png)


### send log events to log01

- `/etc/dhcp/dhcpd/conf`

![image](https://user-images.githubusercontent.com/61421800/156953054-448960e9-40ef-4a72-8811-3da173d8d3fd.png)



-`/etc/rsyslog.d/sec350.conf`

![image](https://user-images.githubusercontent.com/61421800/156952984-9a98f882-03cb-4c3a-9ab2-104aa4dcbd9b.png)


Then when viewing on graylog when a dhcp lease is renewed the following is found on graylog

![image](https://user-images.githubusercontent.com/61421800/156952768-342a621c-da41-475d-b994-314e5c748e0f.png)


# Steps for assessment to follow 

- turn on all machines, start moving them to the correct interfaces


## traveler

- login with champuser
- do any setup when login in
- set ip address:`10.0.17.13/24`, default gateway 

![image](https://user-images.githubusercontent.com/61421800/156972214-f1a25205-8e52-450e-aaa0-dba72fcf2b78.png)

-  control panel -> network and internet -> network and sharing center -> ethernet0 status -> properties
- add local admin user: type `lusrmgr` 
- change hostname
- restart
- finish setting up `edge01`
- generate ssh keys
- login to github, upload the public keys

## edge01

- follow commands from [here](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-edge01)
get networking up, making mgmt and wks01 can ping out to google.com

## dhcp01

- move to lan interface
- set ips with netplan

- `sudo netplan apply`
- make sure there is networking 
- `git clone https://github.com/ecrawford-0/tech-journal`
- `cd tech-journal/SEC350/assessment/prep/dhcp/`
- `chmod +x dhcp-setup.sh`
- `reboot

## nginx01 

- move to dmz interface
- set ips with netplan
- `sudo netplan apply`
- make sure there is networking 
- `git clone https://github.com/ecrawford-0/tech-journal`
- `cd tech-journal/SEC350/assessment/prep/dhcp/`
- `chmod +x dhcp-setup.sh`
- `reboot






