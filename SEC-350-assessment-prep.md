
Current network map 

![SEC350-week4 table drawio (3) drawio (1)](https://user-images.githubusercontent.com/61421800/155439119-c6a557ce-33fc-434c-865f-138e865ce107.png)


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

