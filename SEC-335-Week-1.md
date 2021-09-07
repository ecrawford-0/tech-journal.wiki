- changed default password for kali
```
passwd
```
- installed chrome remote desktop
- sign into chrome with a throwaway gmail account 
- went to [https://remotedesktop.google.com](https://remotedesktop.google.com)
- enabled remote desktop on kali machine while logged into the throwaway gmail account

- after logged out of kali machine
- logged into throwaway account on host machine


## Enabling wireguard 
```
sudo sudo nmcli connection import type wireguard file wg0.conf
```