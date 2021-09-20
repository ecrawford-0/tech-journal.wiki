## Introduction
For this lab dhcp was setup in packet tracer. 

## How to create pools
On the dhcp server first go to the service tab and enable DHCP. 


## Working with serverPool



## Assigning ip helper addresses

To allow DHCP broadcasts to cross the router the DHCP relay has to be configured. First go the router, then run the following commands
```
ip helper-address [enter dhcp server address]
```


Any issues you encountered
 
issues included:
- first set ip of dhcp to a different one not on file. So when I changed it to the correct IP address I forgot to update it on the router. 
- also didn't see note of dhcp addresses and set ips to be wrong. 