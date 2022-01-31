
on fw01, the following commands were to allow wks01 to have outside connectivity


First setup NAT


```
configure 
set nat source rule 15 description "NAT FROM LAN TO WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```

![nat-rule](https://user-images.githubusercontent.com/61421800/151841823-28094923-b689-4c32-af2f-0192b8e9aa0b.PNG)


Then add the corresponding LAN IPs for dns forwarding
```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```
![dns-service](https://user-images.githubusercontent.com/61421800/151841936-37b17dac-552b-43cf-a254-4625c5b24806.PNG)

** Note The extra from 172.17.150.2 was a mistake 

Then wks01 can have outside connectivity

![deliverable1](https://user-images.githubusercontent.com/61421800/151842115-12521318-c1d1-441a-890e-43e38aafefe5.PNG)


![deliverable2](https://user-images.githubusercontent.com/61421800/151842114-a71e1926-4554-4f00-ac28-000fe722f1f2.PNG)