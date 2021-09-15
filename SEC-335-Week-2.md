## Active Recon
This week's focus is active recon where the target is being directly interacted with. 



## Host-Discovery Activity
In this week's activity involved using different ways in which to find hosts. This was done with `ping`, `fping`, and `nmap`. 

First I simply sent a single ping to the host `10.0.5.20` with the following command.

```
ping 10.0.5.20 -c 1
```

![1](https://user-images.githubusercontent.com/61421800/132870647-f750287e-f3e8-4295-a632-d3d8b0256f88.PNG)

As shown in the screenshot, the host was up and responded to the ping. After I worked with a teammate to create a 1 line command which would ping a range of hosts to check if they were up or not. Below is the command used.
```
for i in $(seq 2 50); ping 10.0.5.$i -c 1 | grep "64" | cut -d " " -f 4 > sweep2.txt
```
 ![2](https://user-images.githubusercontent.com/61421800/133485366-5a0a2fd4-fd9d-46ac-95e6-ff3edca62780.PNG)

At this point, just using the ping command on its own was quite a sluggish process to ping all the hosts. So `fping` was used which was much faster. I could ping all the hosts in a very short amount of time with the following command. 
```
fping -g 10.0.5.2 10.0.5.50 -qa >> sweep3.txt
```
![3](https://user-images.githubusercontent.com/61421800/133485831-049513d2-006f-4506-b803-6a64170df3d5.PNG)

Notice in the command the flags `g`, `q`, and `a`, were all used. The `g` flag is used to define a range of ips to ping. The `q` flag makes it so there is is not text outputted for each host status. The `a` flag will make it so only hosts with are up are outputted.

The final tool which was used to find hosts is nmap. Nmap is a little different than `ping` or `fping`. First I used nmap to scan the host `10.0.5.20` and used the following command as a not root user. 

```
nmap -sn 10.0.5.20
```  
![4](https://user-images.githubusercontent.com/61421800/132876795-ae4d164e-1337-40a7-acde-40affb06b851.PNG)

Above is a screenshot of the wireshark results. Notice how nmap sends out `SYN` packets. Compared to the other tests, no `SYN` packets were sent out.

After I ran the test again on the host `10.0.5.22` as a non-root user with the following command. I also sent ping to the host. 
```
nmap -sn 10.0.5.22
ping 10.0.5.22 -c 1
```
![6](https://user-images.githubusercontent.com/61421800/132879530-c330e4cd-db99-47c4-a73a-ac5d8c8ee606.PNG)

Notice how the nmap scan didn't actually find the host was up, although when sending a ping to the host it responded. This is because nmap behaves differently as a non-root user. So it is also better to run the command as `sudo`. 

If I run the command as sudo, then nmap will successfully find the host
```
sudo nmap -sn 10.0.5.22
```
![7](https://user-images.githubusercontent.com/61421800/132879536-b2c3ad86-b663-4c1b-91ae-805d87643306.PNG)


Finally I wrote a one-line command which would conduct a nmap `-sn` scan for the hosts `10.0.5.2 - 10.0.5.50` in the following command. 
```
for i in $(seq 2 50); sudo nmap -sn --open 10.0.5.$i | grep 10.0.5 | cut -d " " -f 5 >> sweep4.txt
```

![8](https://user-images.githubusercontent.com/61421800/133488868-d9dc02f5-23cf-4ae6-a959-e3edd4e202c5.PNG)


## Host-Discovery Reflections

## Lab 2.2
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









stuff to maybe delete below
-------------------------------
## Pinging
an icmp ping request can be used to see if a host is up or not. Although icmp can be blocked especially on windows workstations. If a machine doesn't respond to a ping, it either means its offline or icmp is blocked. If icmp is blocked tcp/udp scans with nmap can be used instead. 


### Nmap
Nmap is a very powerful tool but it is noisy, but the OS detection could be outdated 

a normal nmap scan looks like this
```
sudo nmap [scanning options] [timing options] [targets] [outputs]
sudo nmap -sS -T2 192.168.1.44 -oN
```

below are some nmap options
- `-sA` ACK scan
- `-sF` F
