## Introduction

DNS can provide a plethora of useful information for pentesting such as hostnames, the naming conventions, hierarchical namespace and IP resolution. For this particular activity many scripts were created. This week focused on port scanning, doing dns reverse lookups, using nmap, and zone transfers.

- [Port Scanning](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-3#port-scanning) 
- [DNS reverse lookup](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-3#dns-reverse-lookup)
- [nmap finding dns servers](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-3#nmap)
- [Zone transfer](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-3#zone-transfer)
- [Reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-3#reflections)


## Port Scanning 

The first script would check scan an entire network and scan a certain port. The following is what the script looks like. [Here](https://github.com/ecrawford-0/tech-journal/blob/master/SEC335/week3/dnsenumeraton.sh) is the link to the source code uploaded to github as well. 
```
#!/bin/bash
host=$1
port=$2

echo "host,port"
for i in $(seq 0 254); do
    timeout .1 bash -c "echo >/dev/tcp/$host.$i/$port" 2>/dev/null &&
      echo "$host.$i,$port"
done
```

When the script would run it prints the ip address and port number. This is what the output of the script is
![dns-enumeration-output](https://user-images.githubusercontent.com/61421800/134567251-c8b1611f-b96d-4117-bc19-13fa89eeaf20.PNG)

## DNS reverse lookup 
One of the targets which was found in the previous script was `10.0.5.22`. I attempted to perform a zone transfer, but this won't work since the machine is a new windows DNS server. The following command will attempt the zone transfer
```
dig axfr 10.0.5.22
```
![zone-transfer-fail](https://user-images.githubusercontent.com/61421800/134568315-a9141e4f-35c2-49e6-9d6f-15f008d1332d.PNG)

While a zone transfer won't work I can still use nslookup to perform a lookup. The script takes a network prefix and specific dns server to perform the lookup. The following code is what the script looks like. [Here](https://github.com/ecrawford-0/tech-journal/blob/master/SEC335/week3/dnsresolver.sh) is the link to the source code uploaded to github as well.

```
#!/bin/bash
host=$1
server=$2

echo "dns resolution for $host"
for i in $(seq 0 254); do
 nslookup $host.$i $server | grep "name" 
done
```

This is what the output of script is 

![dns-resolver-output](https://user-images.githubusercontent.com/61421800/134567709-401c3c54-0199-403b-91f8-da7ecdd15e14.PNG)

## Nmap 
Finally nmap was used to find the DNS servers, in the following command host discovery was skipped, the output was saved in a grepable format, only port tcp 53 was scanned, and finally only the open ports were reported on.  
```
sudo nmap -Pn 10.0.5.0/24 -p 53 --open -oN dns-servers.txt
```

Then to just extract the ip addresses found the following command was used
```
cat dns-servers.txt | grep "for" | cut -d " " -f 5
```
The screenshot shows the nmap command run as well as the grep command used

![activity-3 1-5](https://user-images.githubusercontent.com/61421800/134568904-5ffb43d4-f20c-40af-b0f9-010dc9487be0.PNG)

In the next command the `-sL` tag was used to list the targets while specifying the dns server. The output was then piped into a grep and cut to just get the name
 
```
sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local" | cut -d " " -f 5,6  
```
![activity-3 1-6](https://user-images.githubusercontent.com/61421800/134570127-8aa579fe-97a2-4b22-aa13-48413ef44dde.PNG)
## Zone transfer
A security researcher deliberately set up a weak dns server which will allow zone transfers to occur. First I found the name servers with the following command
```
nslookup -type=ns zonetransfer.me
```
![nslookup-zonetransfer-me](https://user-images.githubusercontent.com/61421800/134571624-8166f041-d996-4a4e-b017-f49d3cfdaafc.PNG)


The servers to target are `@nsztm1.digi.ninja ` and `@nsztm2.digi.ninja`. The zone transfer was attempted and the results were saved in the file `zt.txt`

The file contents were parsed with the following command 
```
cat zt.txt| grep -E  "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"
```
![activity-3 1-7](https://user-images.githubusercontent.com/61421800/134571765-284f69a6-f434-4420-9333-31cf5a590215.PNG)


## Reflections
First it took awhile to get the first script from deliverable one working. I Had to do a lot of rework of the script from previous week to get it to work. I think this struggling came from being pretty rusty when writing scripts especially in bash. I'll have to a lot more bash practice. Another issue I ran into was that I could to a git push using a password. For the lab I simply copied the code and pasted it into a new file on github. I'll have to look into the authentication tokens eventually. 

As for what I've learned, the zone transfer was definitely new to me. At first it was a little confusing looking at the output since there was so much information, but I think I understand what is going on and what information could be most useful for me.  

***
<p align="left">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SEC-335:-Ethical-Hacking-and-Pen.-Testing">⬅️ home</a>
</p>