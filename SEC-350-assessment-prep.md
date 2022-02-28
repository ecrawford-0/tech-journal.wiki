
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

Make sure mgmt01 can ssh into machine

![image](https://user-images.githubusercontent.com/61421800/156029463-2b9ee4b6-652d-4368-b74c-db502cd2fa80.png)


Allow ping from 

bash script for nginx setup? 



###  passwordless login from windows machine
This was done on mgmt01 to web01. Putty Key Generator was used 

![image](https://user-images.githubusercontent.com/61421800/156015793-9a0ce1a1-0608-415b-964a-4df039066522.png)

The public and private keys were generated

![image](https://user-images.githubusercontent.com/61421800/156015902-5116d644-7215-4c78-b6f9-1561b43e17d0.png)

