

## Setup ca

- add admin user
- use nmtui to change hostname + set networking
- add dns record to 


## Setup firewall
rich firewall rule 

To create a rich firewall rule

```
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11" service name="ssh" accept'
```

To remove a rich firewall rule
```
sudo firewall-cmd --permanent --zone=public --remove-rich-rule='rule family="ipv4" source address="172.16.200.11" service name="ssh" accept'
```


![image](https://user-images.githubusercontent.com/61421800/160438443-706445ef-0637-4662-9f41-54ff8fb8a52b.png)


## create linux certificate authority

sources: https://www.centlinux.com/2021/05/install-easyrsa-certificate-authority-on-centos-rhel-8.html, https://kifarunix.com/setup-openvpn-server-on-rocky-linux-8/

```
sudo dnf install epel-release -y
```

![image](https://user-images.githubusercontent.com/61421800/160433706-0b68f17c-4546-4059-9b30-0bae2b0064bc.png)

```
sudo dnf install openvpn
```

![image](https://user-images.githubusercontent.com/61421800/160433965-3cec93ec-8197-4ef2-8f4e-184a8feefc7f.png)

```
sudo dnf install easy-rsa
```

![image](https://user-images.githubusercontent.com/61421800/160434253-e1b3c6e2-8e65-429b-9dc9-391869c8b3cf.png)


```
sudo mkdir /etc/easy-rsa
sudo cp -air /usr/share/easy-rsa/3/* /etc/easy/rsa
```
initialize PKI
```
sudo ./easyrsa init-pki
```

![image](https://user-images.githubusercontent.com/61421800/160440251-d3cbe026-9ba2-4474-a441-7586593d3f92.png)

Then edit the `openssl-easyrsa.conf` file as `root` and change it so countryName, stateOrProvinceName, localityName, organizationName, organizationalUnitName, and emailAddress are all switched to be supplied, so when the CA cert is generated these values will be asked. Finally build the CA with the following command 

 

```
sudo ./easyrsa --req-c="US" --req-st="Vermont" --req-city="Burlington" --req-org="Champlain College" --req-email="admin@sec350.net" --req-ou="SEC350" build-ca
```
![image](https://user-images.githubusercontent.com/61421800/160468238-c7237420-4cf2-4f64-913f-d3b49f8781cd.png)

## generate CRS on nginx

Allow nginx server outside connectivity to download packages. Edge01 was updated 

![image](https://user-images.githubusercontent.com/61421800/160470631-8205b79b-d735-4041-878c-dbc6aeb7ca70.png)

Then install `easy-rsa` onto the machine 

```
sudo apt install easy-rsa
```

Create a directory in `/etc/easy-rsa/, Then move the scripts to the `/etc/easy-rsa/` directory with the command
```
sudo cp -air /usr/share/easy-rsa/* /etc/easy-rsa/
``` 
initiate pki
```
sudo ./easyrsa init-pki
```
generate the certificate request
```
sudo ./easyrsa gen-req nginx01-emily nopass
```

![image](https://user-images.githubusercontent.com/61421800/160474555-0b6f929d-f0c2-484a-9f63-ff04faf189c7.png)
