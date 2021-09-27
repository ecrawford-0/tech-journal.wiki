## Introduction


## Lab 5-1 NAT Configuration 





Setting NAT interfaces

On R1
```
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
```


```
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
```


On R0
```
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
```

```
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown

```


### routing 

R1
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

R0
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

### Configure Static NAT on Router 1 

```
interface fastEthernet 0/0
ip nat inside
```
```
interface serial 0/0/0
ip nat outside
```

finally a static rule is set with the following command on R1
```
ip nat inside source static 10.0.0.2 50.0.0.1
```

![lab5-static-NAT](https://user-images.githubusercontent.com/61421800/134932509-02c35405-b494-48e8-bf71-b4a05d53d3e9.PNG)



### lab 5-1 screenshots

![lab5-1-R0-configure-router-interfaces-and-routing](https://user-images.githubusercontent.com/61421800/134933251-896ec3e8-14cb-4c40-ac9b-7e81dbc5bdad.PNG)
![lab5-1-R1-configure-router-interfaces-and-routing](https://user-images.githubusercontent.com/61421800/134933252-a541004e-05e1-474d-9f76-e276c747bd6c.PNG)