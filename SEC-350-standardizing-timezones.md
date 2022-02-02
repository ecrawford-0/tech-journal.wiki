# Introduction

By default the logs don't have associated timezone information with them, and this can cause issues if not addressed. The logs will be sent with their time zones, and be collected in UTC instead of EST. 

- [Standardizing on xubuntu machine](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-standardizing-timezones#standardizing-on-xubuntu)
- [Standardizing on centOS machines](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-standardizing-timezones#standardizing-centos-machines)
- [Standardizing on Windows machine](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-standardizing-timezones#standardizing-on-windows)
- [Viewing in graylog](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350-standardizing-timezones#viewing-in-graylog)


## Standardizing on xubuntu
Below is an example of what the logs look like when sent from rw01, notice that there isn't the timezone or year even recorded in the syslogs

![no-timezon](https://user-images.githubusercontent.com/61421800/151820939-92c87bac-bd26-4fe0-8ebf-c20651598a7a.PNG)

To fix this, edit the config file located at `/etc/rsyslog.conf` and comment out the following line

![enable-high-precision-timestamp](https://user-images.githubusercontent.com/61421800/151821454-2d5c7ff5-389f-4fa9-9da5-ed33974606f7.PNG)

After rsyslog was restarted, and another test message can be sent, and this time there will be the more precise 

![test2-sent](https://user-images.githubusercontent.com/61421800/151822032-9b05dbd8-76c6-4603-af09-acef230a7f19.PNG)


## Standardizing centOS machines

both web01 and log01 are centOS machines and to make is so the logs were sent with more precision the following is done.
On web01, the variable needs to be commented out as well 

![web01-comment-out](https://user-images.githubusercontent.com/61421800/151823901-8bdcdeec-6901-40ba-8628-6d2bd9c3e1a6.PNG)

Now the more precise logs are being sent from web01

![deliverable2](https://user-images.githubusercontent.com/61421800/151823915-8a2c805f-7c0f-433f-8182-0a3e7bc79fb2.PNG)


Then the same changes where made on log01

![deliverable3](https://user-images.githubusercontent.com/61421800/151826924-4179f67c-e849-425b-a4b7-98b5f8235d89.PNG)

![send-date-time](https://user-images.githubusercontent.com/61421800/151827127-932901fd-8db4-4976-910f-afe3645568d5.PNG)

## Standardizing on Windows

At the moment there are no windows machines sending logs to log01, but if they were to there are two options. The first would be to set the machine's timezone to UTC. This can easily be changed in the `Date & time` section

![change-windows-timezone](https://user-images.githubusercontent.com/61421800/152241776-51f2c598-6cd3-4fc0-8f89-48c2e39ef47a.jpg)

Although if the workstations need to be in the local time the other option would be to send the logs in UTC. There are many different options for logging softwares, so it could vary based on product.


## Viewing in graylog

Finally on graylog the messages can be viewed and they are in UTC as well.

![deliverable4](https://user-images.githubusercontent.com/61421800/151826926-e79802cc-3838-4e13-a1af-2afd7a201e63.PNG)


