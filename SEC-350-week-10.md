## Introduction

For this week the new machine `ca-emily-crawford` was created. It is a Rocky linux machine which will be setup as a certificate authority. 


Network Map:
  
![network-map drawio (1) drawio](https://user-images.githubusercontent.com/61421800/160949976-bd14b141-f759-4822-ab66-c32d32a66b4c.png)

- [Setup CA](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#basic-setup-ca)
  - [Setup Firewall with rich rules](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#setup-firewall-with-rich-rules)
  - [Installation and Setup linux certificate authority with easy-rsa](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#installation-and-setup-of-linux-certificate-authority-using-easy-rsa)
  - [Signing CRS](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#signing-certificate-requests)
- [Generate CRS on nginx01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#generate-crs-on-nginx)
- [configuring nginx for ssl/tls](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#configuring-nginx-to-use-ssltls)
- [Add CA certificate to Trusted Root Authorities on Windows](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-10/#add-ca-certificate-to-trusted-root-authorities-on-windows)
   


## Basic Setup ca

To setup the ca several things were done, first a named admin user was created called emily-crawford

![image](https://user-images.githubusercontent.com/61421800/160947295-67fbcc87-6f1b-4d48-b005-b36982fcdcde.png)

Next nmuti was used for setting the hostname and networking 

![image](https://user-images.githubusercontent.com/61421800/160947344-306b01f4-e370-43de-bb6f-55be6a1962e6.png)

Finally on mgmt01, a dns record was added for the ca-server and nginx server 

![image](https://user-images.githubusercontent.com/61421800/160947482-a55408f4-f660-4875-867a-63f7096972c5.png)
 

## Setup firewall with rich rules
Next on the ca-server a rich firewall rule was added that would only allow ssh from mgmt01 into the ca-server. The following command was run

```
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11" service name="ssh" accept'
```


![image](https://user-images.githubusercontent.com/61421800/160438443-706445ef-0637-4662-9f41-54ff8fb8a52b.png)



To remove a rich firewall rule the following command is run, it is the same command as adding the rule, but instead of `add-rich-rule` its `remove-rich-rule`
```
sudo firewall-cmd --permanent --zone=public --remove-rich-rule='rule family="ipv4" source address="172.16.200.11" service name="ssh" accept'
```


## Installation and setup of linux certificate authority using easy-rsa


sources: https://www.centlinux.com/2021/05/install-easyrsa-certificate-authority-on-centos-rhel-8.html, https://kifarunix.com/setup-openvpn-server-on-rocky-linux-8/


Next to install the packages to turn `ca-emily-crawford` into a proper certificate authority the following is done. 

```
sudo dnf install epel-release -y
```

![image](https://user-images.githubusercontent.com/61421800/160433706-0b68f17c-4546-4059-9b30-0bae2b0064bc.png)


Openvpn is installed as the `easy-rsa` scripts are used, and it is apart of `openvpn` 
```
sudo dnf install openvpn
```

![image](https://user-images.githubusercontent.com/61421800/160433965-3cec93ec-8197-4ef2-8f4e-184a8feefc7f.png)

Next `easy-rsa` is installed 
```
sudo dnf install easy-rsa
```

![image](https://user-images.githubusercontent.com/61421800/160434253-e1b3c6e2-8e65-429b-9dc9-391869c8b3cf.png)

Next a directory for the `easy-rsa` was created, and were copied into the new directory  
```
sudo mkdir /etc/easy-rsa
sudo cp -air /usr/share/easy-rsa/3/* /etc/easy/rsa
```


Next PKI needs to be initialized
```
sudo ./easyrsa init-pki
```

![image](https://user-images.githubusercontent.com/61421800/160440251-d3cbe026-9ba2-4474-a441-7586593d3f92.png)

Finally build the CA with the following command 

 ```
sudo ./easyrsa --req-c="US" --req-st="Vermont" --req-city="Burlington" --req-org="Champlain College" --req-email="admin@sec350.net" --req-ou="SEC350" build-ca
```
![image](https://user-images.githubusercontent.com/61421800/160468238-c7237420-4cf2-4f64-913f-d3b49f8781cd.png)

## generate CRS on nginx

The next step is to generate a certificate request from the nginx server. But first the nginx server needs to have outside connectivity to download the `easy-rsa` scripts. Edge01 was updated 

![image](https://user-images.githubusercontent.com/61421800/160470631-8205b79b-d735-4041-878c-dbc6aeb7ca70.png)

Then install `easy-rsa` onto the nginx 

```
sudo apt install easy-rsa
```

Again, create a directory in `/etc/easy-rsa/`, Then move the scripts to the `/etc/easy-rsa/` directory with the command
```
sudo mkdir /etc/easy-rsa
sudo cp -air /usr/share/easy-rsa/* /etc/easy-rsa/
``` 
Initiate the PKI again
```
sudo ./easyrsa init-pki
```
Then generate the certificate request 
```
sudo ./easyrsa gen-req nginx01-emily nopass
```

![image](https://user-images.githubusercontent.com/61421800/160474555-0b6f929d-f0c2-484a-9f63-ff04faf189c7.png)

## Signing certificate requests 

Next to sign the certificate from nginx, the csr needed to be moved to the ca somehow. To do this I simply copied and pasted using 2 putty terminals. The certificate request needed to be placed in under the `pki/reqs` directory or else it wouldn't work. Then the following command was used to sign the request    

```
sudo ./easyrsa sign-req server nginx01-emily
```

![image](https://user-images.githubusercontent.com/61421800/160912730-d819488b-3494-4402-8e02-dfec6632d841.png)

Next the signed certificate needed to be moved back over to the nginx server

![image](https://user-images.githubusercontent.com/61421800/160914486-282828b2-5260-4e72-b7ba-cd7db2ece244.png)

## configuring nginx to use ssl/tls

sources: https://docs.nginx.com/nginx/admin-guide/security-controls/terminating-ssl-http/#:~:text=To%20set%20up%20an%20HTTPS,example.com. https://phoenixnap.com/kb/letsencrypt-nginx

The certificate has been created, but now nginx needs to be configured to use the cert. First create a directory for the cert and private key to be stored in, and move them inside

```
sudo mkdir /etc/nginx/ssl
sudo cp /etc/easy-rsa/pki/private/nginx01-emily.key /etc/nginx/ssl
sudo cp /etc/easy-rsa/pki/private/nginx01-emily.crt /etc/nginx/ssl
```

![image](https://user-images.githubusercontent.com/61421800/160937946-e9866de2-d41a-4e83-bd43-095ee78cea4c.png)


Then edit the file at `/etc/nginx/sites-available/default` so that it looks like the following 

![image](https://user-images.githubusercontent.com/61421800/160939512-88beceb5-6556-4354-b249-09f71cdd10eb.png)

Then restart nginx to apply the changes
```
sudo systemctl restart nginx
```

## Add CA certificate to Trusted Root Authorities on Windows

sources: https://docs.microsoft.com/en-us/skype-sdk/sdn/articles/installing-the-trusted-root-certificate.


At this point it is possible to browse to nginx01 via https, but the certificate isn't trusted 

![image](https://user-images.githubusercontent.com/61421800/160939971-e7732f82-336b-4e5f-85f9-1be29388d43f.png)

To download the CA's certificate I opened a putty connection to ca-emily, and copied the certificate and pasted it onto the local machine 

![image](https://user-images.githubusercontent.com/61421800/160945528-5413ef8a-bde2-4a32-96e5-d4daa5e85b51.png)

Next open `mmc.` and run as an administrator 

Under `file -> Add/Remove Snap-in`

![image](https://user-images.githubusercontent.com/61421800/160944238-b8ff1489-d11d-4249-beb9-fb84131fa022.png)

select Certificates

![image](https://user-images.githubusercontent.com/61421800/160944295-1404b966-3745-4aaa-8f02-9d34cb1c86a0.png)

click add and select `Computer account`

![image](https://user-images.githubusercontent.com/61421800/160944744-5f2c7ec5-636b-4611-9704-b91fa5cb5164.png)

Under Trusted Root Certification Authorities Right-Click `All Tasks-> Import`


![image](https://user-images.githubusercontent.com/61421800/160945686-4b63bed4-56a2-43d1-9dff-1f3671471b7f.png)

Then it will bring up a Certificate Import Wizard

![image](https://user-images.githubusercontent.com/61421800/160945811-813ae5a0-9efd-499c-881d-0a981e994266.png)

select the server's cert 

![image](https://user-images.githubusercontent.com/61421800/160945861-36aa9b59-0888-42fc-ae98-0cca6d32af56.png)

Click through the default settings given, at the end it will look similar 

![image](https://user-images.githubusercontent.com/61421800/160945933-eb50e2f9-7d48-438b-9937-2ad86576d690.png)


The certificate should appear with the other Trusted Root Authorities 

![image](https://user-images.githubusercontent.com/61421800/160946779-6f81d846-c8be-4c01-9cd1-daf15b23fcbd.png)


Then when browsing back to `nginx01` on mgmt, it should show that that the certificate is OK.

![image](https://user-images.githubusercontent.com/61421800/160946918-30e408c2-9a75-4759-b694-6fd073a73917.png)
 
