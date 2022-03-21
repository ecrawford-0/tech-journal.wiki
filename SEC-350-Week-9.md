

## Install and config wiregaurd client on traveler 

Wiregaurd was installed on traveler

![image](https://user-images.githubusercontent.com/61421800/159281528-77067b49-61f6-4f8c-bcb7-eabd055a56c7.png)

Then a new vpn tunnel was created called `mgmt-vpn`.

![image](https://user-images.githubusercontent.com/61421800/159281863-b8fb8618-8e2d-4395-91bf-36b91eefa5f8.png)

Next the public key from traveler was copied over to edg01 by ssh->jump->ssh->edg01 Then the following commands were used 

```
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
```
For the last command the run command will generate the public/private keypair for edge01, and the public key is copied to traveler.

![image](https://user-images.githubusercontent.com/61421800/159291266-bae73afb-fa84-4911-9eb8-7b0165d28989.png)

![image](https://user-images.githubusercontent.com/61421800/159291173-d1a6e660-84f8-49ad-8a2d-74431dbf16af.png)

Then when running and ipconfig it shows the new ip address as well as being able to successfully ping `10.0.17.113`

![image](https://user-images.githubusercontent.com/61421800/159291680-577c06ba-faca-4034-ac63-c0c973b7ea60.png)
 
## Create new firewall rules 

VPN-TO-LAN

![image](https://user-images.githubusercontent.com/61421800/159294119-dc63d64e-f62f-42cc-8c9c-d6c8ae451f15.png)

LAN-TO-VPN

![image](https://user-images.githubusercontent.com/61421800/159294802-3fa6b10b-85bc-4429-9680-4ac7a99ad934.png)


## Set VPN zones 


## fw01-mgmt

## Allow RDP

## RDP traveler -> mgmt-emily

 