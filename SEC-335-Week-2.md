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
![4](https://user-images.githubusercontent.com/61421800/132876795-ae4d164e-1337-40a7-acde-40affb06b851.PNG)
![6](https://user-images.githubusercontent.com/61421800/132879530-c330e4cd-db99-47c4-a73a-ac5d8c8ee606.PNG)
![7](https://user-images.githubusercontent.com/61421800/132879536-b2c3ad86-b663-4c1b-91ae-805d87643306.PNG)
