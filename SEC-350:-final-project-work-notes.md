
## Setting firewalls up

## Setting the apache webserver up 

Firewall rule for nat translation added
![image](https://user-images.githubusercontent.com/61421800/164872100-c1b11406-55ba-413b-ac91-a9e5f32e42d4.png)

Packages installed with command
```
sudo yum install httpd
```
Then local firewall was updated to allow httpd
```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
file at `/var/www/html/index.html` was edited
![image](https://user-images.githubusercontent.com/61421800/164872714-9cc11575-8d21-4da4-8083-fc9cec8cec92.png)

Then apache was started
```
sudo systemctl start httpd
```


![image](https://user-images.githubusercontent.com/61421800/164872763-efd4d099-2688-43d6-80bc-83fa0a0a02a2.png)


## configuring xubuntu

![image](https://user-images.githubusercontent.com/61421800/164873862-0c72338d-85b5-4347-a4d3-293863b42f5e.png)

![image](https://user-images.githubusercontent.com/61421800/164873870-ebea8134-1be9-43f2-8fc9-e348209f6025.png)

![image](https://user-images.githubusercontent.com/61421800/164874106-9bce74e9-9740-4cdb-9f62-984e9a947570.png)

## set dns up

![image](https://user-images.githubusercontent.com/61421800/164874840-d071c365-ecad-4bf5-8ffb-926ca12cbbbc.png)

## add named users to systems

- setup domain user, 
- xubuntu
- centos

## join wks01 to domain

AD DS was installed, Srv was promoted. Root domain was called `group1.local`

![image](https://user-images.githubusercontent.com/61421800/164873512-430b817f-46df-47b3-953f-cdcdca16b0f2.png)

![image](https://user-images.githubusercontent.com/61421800/164873556-7d7eb0aa-5610-4a48-9cf3-7f5c1a99e147.png)


