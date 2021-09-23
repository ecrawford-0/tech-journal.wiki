# Introduction
This week's focus is active recon where the target is being directly interacted with. The class activity covered host discovery via ping, fping, and nmap. This week's lab covered port scanning with nmap.

- [host discovery](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-2#host-discovery-activity)
- [host discovery reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-2#host-discovery-reflections)
- [port scanning](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-2#lab-22---port-scanning)
- [port scanning reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-2#port-scanning-reflections---completed-on-91621)

# Host-Discovery Activity
In this week's activity involved using different ways in which to find hosts. This was done with `ping`, `fping`, and `nmap`. 

### ping command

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

### fping command

At this point, just using the ping command on its own was quite a sluggish process to ping all the hosts. So `fping` was used which was much faster. I could ping all the hosts in a very short amount of time with the following command. 
```
fping -g 10.0.5.2 10.0.5.50 -qa >> sweep3.txt
```
![3](https://user-images.githubusercontent.com/61421800/133485831-049513d2-006f-4506-b803-6a64170df3d5.PNG)

Notice in the command the flags `g`, `q`, and `a`, were all used. The `g` flag is used to define a range of ips to ping. The `q` flag makes it so there is is not text outputted for each host status. The `a` flag will make it so only hosts with are up are outputted.

### nmap command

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


## Host-Discovery Reflections - completed on 9/16/21

As for reflection after I completed the assignment the most difficult part or time consuming part was trying to remember how to use bash. Although in the end I chose to do single line commands instead. I think I liked `fping`'s utility more than writing the ping sweep command as it was very fast and could tell which hosts responded to the ping. I used nmap before in previous classes, but it's always a good tool. I didn't realize how it behaves differently when running as a non-privileged user or not, since I always ran nmap as `sudo` before. One thing that was completely new was the `cut` command. It is a very simple yet useful command, and I wish I knew of it before as it would've come in handy for many different applications. 
***
# Lab 2.2 - Port Scanning

In this lab the target it utilized the kali machine scanning the windows target machine with nmap.
First a ping was sent from the windows to the kali machine, and this succeeded. Although when trying to ping the windows machine from the kali machine it failed because by default icmp is not allowed on windows workstations. The first nmap test was run to try connect to port 9999, although it was filtered. This doesn't necessarily mean open as the firewall could be filtering out the connection.  
 
Next I enabled remote desktop on the windows machine with the following command in a powershell prompt
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
![enable-rdp](https://user-images.githubusercontent.com/61421800/133629032-408dc90d-0061-4378-a3e7-cf7ade00dc1d.PNG)
I then ran the following command to scan for the open port after. The `p` flag is used to specify what port to scan for.

```
sudo nmap 10.0.17.100 -p 3389
```

![2](https://user-images.githubusercontent.com/61421800/133630426-8ad3d0a9-2b75-4adb-8657-02b8025bdd4f.PNG)

On the windows machine, it will try to go asleep as it is in balanced mode. To disable this feature, change the power scheme from balanced to high performance run the command 
```
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```
Then make sure it changed with the following command. It should show the `*` symbol near high performance
```
powercfg -list
```
![enable-high-performance-mode](https://user-images.githubusercontent.com/61421800/132997491-66dfeeb0-1182-42fe-bbdb-bf55ecec4361.PNG)


### Initiate rdp connection from kali machine to windows machine.
Next I connected to the windows machine with the kali machine using `remmina`.  First I needed to install remmina with the following commands
```
sudo apt-get update
sudo apt-get install remmina
```
After run the remmina application. Enter the ip address of the windows machine.

![remmina1](https://user-images.githubusercontent.com/61421800/132997793-dc7426ce-32b0-4729-a32f-3de1c8b5d3b6.PNG)

Accept the certificate details, then login with credentials for the machine. If everything went correctly, then the windows machine can be controlled via remmina.

![remmina4](https://user-images.githubusercontent.com/61421800/132997840-6f024e37-3b21-4866-9f30-8643a13e4e2d.PNG)

### different nmap scans

After I used nmap to look for specific version of the system, try to gain more info about the host, scan multiple ports, and run a traceroute against the windows host as well. 

The first nmap scan for version detection using the `V` flag, below is the command used to find info about the version of the system. Also notice the `s` flag, that means verbose and provides more information overall.
```
sudo nmap -sV 10.0.17.100 -p 3389
```
  
![4](https://user-images.githubusercontent.com/61421800/133631636-e8f07223-11ee-4b58-a448-409a3d1b77df.PNG)

Next I used the `A` flag to try and gain even more information about host, although notice that the OS detection is not very accurate since it guessed the machine was running windows XP which was not true. This flag also runs a traceroute on the host as well.
```
sudo nmap -A 10.0.17.100 -p 3389
```

![5](https://user-images.githubusercontent.com/61421800/133632262-4ea4c917-b477-43eb-975d-6063f6b2a90c.PNG)


Next I ran a scan on the ports 1 through 6000 with the following command 
```
sudo nmap 10.0.17.100 -p 1-6000
``` 
![6](https://user-images.githubusercontent.com/61421800/133632264-3dc10e3d-67c9-4c95-b332-caa57b557ac6.PNG)

Next on the windows machine I turned on file and printer sharing which opened up more ports on the windows machine. So when I ran the previous command command, the scan found more ports were open.

![7](https://user-images.githubusercontent.com/61421800/133632265-0243df24-586c-4c0a-b453-ede799835fce.PNG)

Next I did a version scan on the ports which were previously found in the command below.

```
sudo nmap 10.0.17.100 -p 135,139,445,3389,5040,5357 -sV
```
![8](https://user-images.githubusercontent.com/61421800/133632266-193402f1-5b68-48bb-a322-0b1a0e322c95.PNG)

In the last scan used the `A` flag again against the exposed ports. 
```
sudo nmap 10.0.17.100 -p 135,139,445,3389,5040,5357 -A
```
![9](https://user-images.githubusercontent.com/61421800/133632267-6836c0d5-9f05-4213-97e3-64a508f6de65.PNG)

## Port Scanning Reflections - completed on 9/16/21

After I completed this assignment I thought it was a pretty straightforward lab. The one tiny roadblock was remmina was not installed on my machine, so I had to run two extra commands. Also the actual nmap scans would take a little bit to complete especially the last scan that involved the command `sudo nmap 10.0.17.100 -p 135,139,445,3389,5040,5357 -A`. It was useful to learn how to set a computer to high performance mode from balanced mode via powershell command. Since I was confused as to why I couldn't connect to my windows machine after day. I believe this was due to the machine entering sleep mode, then after I made it so the machine was in High Performance mode I haven't had connection issues. I also didn't realize how inaccurate the OS detection was as I rarely used nmap to detect the OS version.

***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SEC-335:-Ethical-Hacking-and-Pen.-Testing">⬅️ home</a>
</p>