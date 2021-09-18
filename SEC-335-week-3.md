
## Class Activity 3.1
```
sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local" | cut -d " " -f 5  
```

deliverable 7.
```
cat zt.txt| grep -E  "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"
```

## Reflections
- took awhile to get script working. Had to do a lot of rework of the script from previous week to get it to work. 
- couldn't use github password to push scripts to github
