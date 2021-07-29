upgrade 
```
apt-get upgrade
```

```
apt-get install wireguard-dkms
```

go to wireguard directory 
```
cd /etc/wireguard
```

generate the private key and lock down viewing permissions

```
wg genkey > privatekey
chmod 400 privatekey
```

generate the public key 

```
wg pubkey < privatekey > publickey 
```

doing the following will get the value for the public key with the private key
```
wg pubkey < privatekey 
```


for the config file

```
[Interface]
Address = 10.84.0.1/24
ListenPort = 12000
PrivateKey = [Enter the private key that was generated earlier here]

[peer]
PublicKey = [Enter the publicKey from wriregaurd on client machine 
PresharedKey = [Copy preshared key from client]
AllowedIPs = 10.84.0.100/32
```


On the client machine click create blank tunnel and enter the following
```
[Interface]
PrivateKey = this should be something generated already by wireguard
ListenPort = this port is something that the local computer will listen on 
Address = this is the client's ip address when it connects to the tunnel
DNS = any dns servers, if this is a company it could point to some internal dns server 
MTU =

[Peer] <- the remote vpn info

PublicKey = this is the public key from the server 
PresharedKey = this is like a password, it isn't required, but is good for security  
AllowedIPs = this is a range of ip's the client is allowed to have
Endpoint = the ip address of the vpn server 
PersistentKeepAlive =

```


```
[Interface]
PrivateKey = [this should be something generated already by wireguard]
ListenPort = 56000
Address = 10.84.0.100/24
DNS = 8.8.8.8, 8.8.4.4, 1.1.1.1
MTU = 128

[Peer]
PublicKey =  this is the public key from the server 
PresharedKey = this is like a password, it isn't required, but is good for security  
AllowedIPs = 10.84.0.0/24
Endpoint = 35.238.12.68:12000
PersistentKeepAlive = 25

```
