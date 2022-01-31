By default when sending logs sent do not have associated timezones with incoming logs and could cause possible issues

![no-timezon](https://user-images.githubusercontent.com/61421800/151820939-92c87bac-bd26-4fe0-8ebf-c20651598a7a.PNG)

Then edit the config file located at `/etc/rsyslog.conf` and comment out the following line

![enable-high-precision-timestamp](https://user-images.githubusercontent.com/61421800/151821454-2d5c7ff5-389f-4fa9-9da5-ed33974606f7.PNG)

After rsyslog was restarted, and another test message can be sent, and this time there will be the more precise 

![test2-sent](https://user-images.githubusercontent.com/61421800/151822032-9b05dbd8-76c6-4603-af09-acef230a7f19.PNG)

Then on web01, the same variable needs to be commented out as well 

![web01-comment-out](https://user-images.githubusercontent.com/61421800/151823901-8bdcdeec-6901-40ba-8628-6d2bd9c3e1a6.PNG)

Now the more precise logs are being sent from web01

![deliverable2](https://user-images.githubusercontent.com/61421800/151823915-8a2c805f-7c0f-433f-8182-0a3e7bc79fb2.PNG)

Then the same changes where made on log01

![deliverable3](https://user-images.githubusercontent.com/61421800/151826924-4179f67c-e849-425b-a4b7-98b5f8235d89.PNG)

![send-date-time](https://user-images.githubusercontent.com/61421800/151827127-932901fd-8db4-4976-910f-afe3645568d5.PNG)

Finally on graylog the messages can be viewed and they are in UTC

![deliverable4](https://user-images.githubusercontent.com/61421800/151826926-e79802cc-3838-4e13-a1af-2afd7a201e63.PNG)


