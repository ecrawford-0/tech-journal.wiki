## Active Recon
This week's focus is active recon where the target is being directly interacted with. 

## Pinging
an icmp ping request can be used to see if a host is up or not. Although icmp can be blocked especially on windows workstations. If a machine doesn't respond to a ping, it either means its offline or icmp is blocked. If icmp is blocked tcp/udp scans with nmap can be used instead. 


### Nmap
Nmap is a very powerful tool but it is noisy, but the OS detection could be outdated 

a normal nmap scan looks like this
```
sudo nmape [scanning options] [timing options] [targets] [outputs]
sudo nmap -sS -T2 192.168.1.44 -oN
```

below are some nmap options
- `-sA` ACK scan
- `-sF` F
-
-
-
-
-


## Lab

![1](https://user-images.githubusercontent.com/61421800/132870647-f750287e-f3e8-4295-a632-d3d8b0256f88.PNG)

```
nmap -sn 10.0.5.20
```


```
for i in $(seq 2 50); ping 10.0.5.$i -c 1 | grep "64" | cut -d " " -f 4 >> sweep2.txt
```

![2](https://user-images.githubusercontent.com/61421800/132887978-cf51936d-4ea5-4383-b558-7a545a80fa0c.PNG)


```
for i in $(seq 2 50); fping 10.0.5.$i | grep "alive" | cut -d " " -f 1 >> sweep3.txt
```
![3a](https://user-images.githubusercontent.com/61421800/132887988-3e2bf5bf-5345-4344-a62d-8ad6e465b47e.PNG)
![3b](https://user-images.githubusercontent.com/61421800/132887996-6465dbfe-ba47-4f41-af09-4e758245a77b.PNG)



![4](https://user-images.githubusercontent.com/61421800/132876795-ae4d164e-1337-40a7-acde-40affb06b851.PNG)

![6](https://user-images.githubusercontent.com/61421800/132879530-c330e4cd-db99-47c4-a73a-ac5d8c8ee606.PNG)
![7](https://user-images.githubusercontent.com/61421800/132879536-b2c3ad86-b663-4c1b-91ae-805d87643306.PNG)


![8](https://user-images.githubusercontent.com/61421800/132888021-b8cfffcc-7a91-4821-9bdf-34340eb76e76.PNG)


```
for i in $(seq 2 50); sudo nmap -sn --open 10.0.5.$i | grep 10.0.5 | cut -d " " -f 5 >> sweep4.txt
```













# Lab 2.2
commands to enable rdp on windows machines
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

On the windows machine, it will try to go asleep. To disable this feature, change the power scheme from balanced to high performance
run the command 
```
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```
Then make sure it changed with the following command. It should show the `*` symbol near high performance
```
powercfg -list
```
![enable-high-performance-mode](https://user-images.githubusercontent.com/61421800/132997491-66dfeeb0-1182-42fe-bbdb-bf55ecec4361.PNG)


## Initiate rdp connection from kali machine to windows machine.
First I needed to install remmina with the following commands
```
sudo apt-get update
sudo apt-get install remmina
```
After run the remmina application. Enter the ip address of the windows machine.

![remmina1](https://user-images.githubusercontent.com/61421800/132997793-dc7426ce-32b0-4729-a32f-3de1c8b5d3b6.PNG)

Accept the certificate details, then login with credentials for the machine. If everything went correctly, then the windows machine can be controlled via remmina.

![remmina4](https://user-images.githubusercontent.com/61421800/132997840-6f024e37-3b21-4866-9f30-8643a13e4e2d.PNG)


