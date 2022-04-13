## Introduction 

This week's lab covered log visualization. As the raw message of the logs don't provide as much useful information. To fix this extractors were used to to pull out information and make new fields. 

- [Setting up the authentication stream](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-12/#setting-up-the-authentication-stream)
- [Creating a stream ruleset and testing it](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-12/#creating-a-stream-ruleset-and-testing-it)
- [Adding an Extractor with grok pattern for failed logins](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-12/#adding-an-extractor-with-grok-pattern-for-failed-logins)
- [Adding an Extractor with grok pattern for successful logins](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-week-12/#adding-an-extractor-with-grok-pattern-for-successful-logins) 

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


## Adding an Extractor with grok pattern for failed logins 

Under the `System` menu `Grok Patterns` was selected

First a failed login event was created, then the ID from the log was copied as well as the source index

![image](https://user-images.githubusercontent.com/61421800/163091841-6fb4bfff-7fe0-47cc-bedf-e17376df3915.png)

Then navigating to `System/Inputs` under `Inputs` for `syslog-udp` the option `Manage extractors` was selected   

![image](https://user-images.githubusercontent.com/61421800/163092711-4cbfb768-35b5-499e-9bf0-e69504508565.png)

Both values were copied and pasted into a Message for adding an extractor for `syslog-udp`

![image](https://user-images.githubusercontent.com/61421800/163091925-75d0ab3d-2c8a-4414-b100-1444a902b58d.png)

For the `message` field `Grok pattern was selected`

![image](https://user-images.githubusercontent.com/61421800/163092042-122c124b-2ea4-40e4-adfd-377f90ada246.png)

The following was set for the Pattern 

```
 invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}
```

![image](https://user-images.githubusercontent.com/61421800/163092883-8bd7379a-a36b-4a04-ac83-2319fd5efaa8.png)

Then for the Condition it was set to only attempt extraction if the field contained the string `Failed password for invalid user`. As well the extracter was given the name `SSHD_INVAL_USER`

![image](https://user-images.githubusercontent.com/61421800/163092989-d93b0f17-0651-4118-8d1f-bef00f114adf.png)

Below is a screenshot of the configured extracter 

![image](https://user-images.githubusercontent.com/61421800/163093080-ebbf83ec-40de-43b6-bd3f-bbdb2f724b5a.png)

Then to test the extractor an invalid user was tested and it shows that the `sshd_client_ip` and `sshd_invalid_user` were broken into their own fields

![image](https://user-images.githubusercontent.com/61421800/163093476-0f4f7e53-3673-437b-8506-ec7d38929638.png)

## Adding an Extractor with grok pattern for successful logins 

Next an extractor was created for a successful ssh logins. The same process was used as creating the invalid user login detected. Although the stream rule was modified to allow successful logins as well. But first the authentication stream was edited to include successful logins as well as the failed authentications.

The screenshot below shows the changes made to the stream rules 
    
![image](https://user-images.githubusercontent.com/61421800/163099407-5d63bc6f-cce9-4e7f-9e8f-d707ec9c27df.png)

After that change was made there was a successful login and the ID and index were copied 
 
![image](https://user-images.githubusercontent.com/61421800/163096460-96fd47f0-65b9-4be7-ab05-c68077367bee.png)

This was copied and loaded into the `syslog-udp` extractor config

![image](https://user-images.githubusercontent.com/61421800/163096616-d9ee5020-1c43-4c0a-a17d-21ff785cce91.png)

The Grok pattern was selected 

![image](https://user-images.githubusercontent.com/61421800/163096675-bc98f25b-60ab-479c-8c48-c695caaf9edd.png)

The following was set for the pattern
```
(?<sshd_result>Accepted) %{WORD:sshd_auth_type} for %{USERNAME:sshd_user} from %{IP:sshd_client_ip} port %{NUMBER:sshd_port} %{WORD:sshd_protocol}
```

![image](https://user-images.githubusercontent.com/61421800/163097495-f908f8f2-9451-4895-ac3e-5988f49da641.png)


Then for the condition it was set so it will only attempt extraction if field contains the string `Accepted password for`.
Then finally the extractor was called `SSHD_SUCCESS`

![image](https://user-images.githubusercontent.com/61421800/163098941-ab445cac-479b-4b11-ba78-de36696c6ea2.png)

Then when a succesful login was recorded the message had the extracted fields included 

![image](https://user-images.githubusercontent.com/61421800/163099206-f8be6c64-c370-4a36-a53f-0215a23ace73.png)


