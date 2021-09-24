- Include any notes on using Packet Tracer
- Identify any issues your ran into and how you resolved- including commands to review configuration and status


## Introduction
In this lab a small enterprise network was designed and created. Below is a screenshot of the network. 




## Troubleshooting

DHCP caused issues the machine directly connected to the router or the switch the dhcp server was connected didn't work. Made sure to use the ip-helper command, but it didn't make a difference. I then made sure to add the corresponding vlan interface on all the switches. This seemed to actually fix my issue. So when DHCP is failing here are places to look
1. DHCP pools
2. Routers/switches - make sure vlans have actual networks associated with them
3. make sure device is connected to correct port
