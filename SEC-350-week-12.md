## Introduction 

This week's lab covered log visualization.

## Setting up the Authentication stream

This is a stream which will have only the failed authentication events in it. First a new index was created

![image](https://user-images.githubusercontent.com/61421800/163046378-d9bb478a-87f0-41e0-8f9c-c86f25600789.png)

Then the stream was created and the default index set was set to the authentication index that was just created 

![image](https://user-images.githubusercontent.com/61421800/163046511-0e43fdc4-8c6b-4c17-80e5-9b78b4a83d11.png)

## Creating a stream ruleset and testing it

Then using putty an invalid login was generated. From the log a new stream rule was created.   

![image](https://user-images.githubusercontent.com/61421800/163047609-ae6b6f9f-a202-487b-9e53-6221656f43aa.png)

For the first iteration of this rule it would check that the `facility_num` is 4 and the `level` is 6.

![image](https://user-images.githubusercontent.com/61421800/163048495-93bca307-97be-4304-952b-77d5b723354b.png)


Although when having a failed login from the local machine and not over a ssh connection, this current rule won't work as the `facility_num` and `level` is different. The following shows what the rule would need to be. Since there seems to be no `OR` function in graylog, regex is used instead.

![image](https://user-images.githubusercontent.com/61421800/163048167-75a8877f-dcc7-4d81-8e36-6b868a251a56.png)

The following shows what logs appear in the authentication stream after entering an invalid user on the local system followed by an invalid password on the system. Then on ssh an invalid user, followed by an invalid password.

![image](https://user-images.githubusercontent.com/61421800/163049923-0708a3c5-0fac-4724-b14f-53c422cdef2e.png)

Then on `edge01` and `fw-mgmt` the following changes commands were run to log the authorization events 

```
set system syslog host 172.16.200.10 facility auth level all
set system syslog host 172.16.200.10 facility authpriv level all
```
![image](https://user-images.githubusercontent.com/61421800/163054368-96ccbf3b-b3c4-4452-be3b-acd16affdeb6.png)

Then by testing a invalid user through ssh to both edge01 and fw-mgmt-emily 


![image](https://user-images.githubusercontent.com/61421800/163054049-ba59103f-3c63-43cf-a2c2-7c02b441f852.png)

The same was tested on both jump-emily and dhcp01-emily 

![image](https://user-images.githubusercontent.com/61421800/163055127-80ac9976-c9bb-428d-9ab4-328154d9957c.png)


## Adding an Extractor with grok pattern
 

