## Overview

For this week there were 2 labs. In the first one, more security controls were added such as adding ssh access with rsa keys from rw01 to fw01 and logging authorization events to web01 and fw01. For the second lab graylog was setup on log01 and the logs from web01 were sent to this logging software. 

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/61421800/151281437-380eddc9-308d-48b5-945a-23a646bff843.png)


## Lab 2.1 content:

 [Changes made on vyos machine](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Vyos-Initial-Setup-and-Configuration#more-vyos-additions---done-in-week-2)
  - [Changing the default password for the vyos user](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#changing-the-default-password-for-the-vyos-user)
  - [Enabling ssh on the WAN interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#enabling-ssh-on-the-wan-interface)
  - [Allowing ssh access to vyos machine from rw machine](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Vyos-Initial-Setup-and-Configuration#allowing-ssh-access-to-vyos-machine-from-rw-machine)
  - [Reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Vyos-Initial-Setup-and-Configuration#week-2-additional-configuration-reflections)

[log01 Additions](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#week-2-additions)

- [Custom rsyslog drop in file](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog/#custom-rsyslog-drop-in-file) 
- [setup authpriv messages](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#setup-authpriv-messages)
  - [setup on web01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Initial-Setup-of-Syslog#setup-authpriv-on-web01)
  - [setup on fw01](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Initial-Setup-of-Syslog#setup-authpriv-on-fw01)

- [Reflections](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350%3A-Initial-Setup-of-Syslog#week-2-addition-reflections)

## Lab 2.2 content:
- [Graylog installation](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog)
   - [Install dependencies](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-dependencies)
   - [Install mongodb](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-mongodb)
   - [Install elasticsearch](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-elasticsearch)
   - [Install Graylog](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-graylog)
   - [Web interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#web-interface)
   - [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#reflection)

    