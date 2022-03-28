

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


```
sudo ./easyrsa build-ca
```
![image](https://user-images.githubusercontent.com/61421800/160441367-9d1615fd-72b1-4587-bac4-755a299de958.png)
