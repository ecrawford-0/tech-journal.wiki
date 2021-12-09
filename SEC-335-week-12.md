## Introduction

For this lab, pivoting and port forwarding was used in order get ssh access to a target. These are useful techniques as it is not always the case that ssh will be open on a target to allow anyone access and is usually only limited to trusted network/ip. 

- [Simple SSH Single Port Forwarding](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-12/#simple-ssh-port-forwarding)
- [Simple Port Forwarding via AWS](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-12/#simple-port-forwarding-via-aws)

## Simple SSH port forwarding

One way of getting into a target is to use SSH itself as its possible to create an ssh tunnel from another ssh connection to reach a target. For the following example the Administrator account on `10.0.5.31` was used to ssh into the nancurinur machine with gandalf's account. 

First on the pivoting machine below is the general syntax

```
ssh -N -L [any port to set open on the local machine]:22 [User to pivot with]@[ip address of machine to pivot with]
```

So for pivoting to the `10.0.5.32` machine using the `10.0.5.31` machine using the Administrator account, the following command is used. 

```
ssh -N -L 9999:10.0.5.32:22 Administrator@10.0.5.31
```

After this is setup, the prompt to enter the users account will be asked, and the connection to be setup. The end of the tunnel is binded  to the port `9999` on the host machine. Next in another terminal can be used to ssh into the `10.0.5.32`machine.  For getting into the `10.0.5.32` machine the following ssh command was used.

```
ssh gandalf@127.0.0.1 -p 9999
```
![deliverable-1](https://user-images.githubusercontent.com/61421800/145440764-3abc3982-9806-4aac-a29c-6167aa1806c4.jpg)

## Simple Port forwarding via AWS

For this method an aws webserver is used to pivot and have the amazon's webservers' ip address rather than the ISPs address. 

First the aws machine is setup. 

....

Finally with the proxy setup the following command is used. Now the ip has been changed when checking on ipify.org
```
ssh -D 12345 -i aws/SEC335-2.pem ubuntu@ec2-52-205-253-119.compute-1.amazonaws.com
```

![deliverable2](https://user-images.githubusercontent.com/61421800/145440766-8ebcf32d-302f-493b-9ec6-0e3ab6d1c355.jpg)
