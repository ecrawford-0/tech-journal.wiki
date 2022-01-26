## Introduction

Graylog is an open source logging system and it was installed on `log01`


- [Install dependencies](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-dependencies)
- [Install mongodb](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-mongodb)
- [Install elasticsearch](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-elasticsearch)
- [Install Graylog](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#install-graylog)
- [Web interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#web-interface)
- [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-350:-Setup-and-configuration-of-Graylog#reflection)

### Install dependencies 
First install the packages with the command

```
sudo yum install java-11-openjdk-headless.x86_64
```

![install dependencies](https://user-images.githubusercontent.com/61421800/151100424-52959a10-f102-44e8-9261-60807493293a.jpg)

### Install mongodb

Next create a file located in `/etc/yum.repos.d/mongodb-org.repo`
Add the following to the file 
```
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```

![monodb-repo](https://user-images.githubusercontent.com/61421800/151100459-2d7c1f3b-945d-44fe-bd39-3c347a3c7024.jpg)

Then install mongodb with yum
```
sudo yum install mongodb-org
```

![yum-install-mongodb](https://user-images.githubusercontent.com/61421800/151100494-3f403b99-c68a-4512-a9ee-98456de8eda9.jpg)

Next enable and start mongodb 
```
sudo systemctl daemon-reload
sudo systemctl enable mongod
sudo systemctl start mongod
sudo systemctl status mongod
```

![mongod-status-active](https://user-images.githubusercontent.com/61421800/151100844-0f64eeb6-c617-4797-95b0-c0a3955c69a9.jpg)

### Install elasticsearch 

After elasticsearch is installed with the GPG key
```
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```

Then add the following to the repository file located in `/etc/yum.repos.d/elasticsearch.repo`
```
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```


Finally install the latest version of elasticsearch
```
sudo yum install elasticsearch-oss
```

Then edit the elasticsearch configuration file naming a cluster to `graylog` as well as uncommenting the line `action.auto_create_index: false `

Then enable and start elasticsearch 
```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch
sudo systemctl restart elasticsearch
sudo systemctl status elasticsearch
```

### Install Graylog
Finally install the Graylog repository as well as installing the latest version with yum.
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm

sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
```

![install-graylog-repo](https://user-images.githubusercontent.com/61421800/151101563-c543a656-613a-45ca-98b4-b083fcd6f274.jpg)

Next to edit the configuration 
the `password_secret` and `root_password_sha2` are required

For creating a password `root_password_sha2` use the following command
```
echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1
```
Then copy the output and put it in the file
To generate the `password_secret` run the command 
```
pwgen -N 1 -s 96
```
Then copy the output and put it in the file

Finally the firewall rule was updated to allow port 9000 through
```
sudo firewall-cmd --add-port=9000/tcp --permanent
sudo firewall-dm --reload
```
![reload-firewall](https://user-images.githubusercontent.com/61421800/151104673-3520b680-78bf-4314-8266-279daac07e9b.jpg)


## Web interface
Then on rw01 graylog can be accessed as well as logging in with the root account and password

![deliverable1](https://user-images.githubusercontent.com/61421800/151104942-95f3d95f-e0f0-40de-9bac-d7e2a7261d76.jpg)

Next the an input was configured and this was a type of syslog UDP

![graylog-input](https://user-images.githubusercontent.com/61421800/151106175-83e35f12-125b-4ea4-91ef-cc886f6b5084.png)

This input was configured within the interface and below are all the options used. One thing to note is that port `1514` is used.

![chnage-syslog-upd-input](https://user-images.githubusercontent.com/61421800/151106158-ae1f198c-3df0-477c-a32c-4c115b82d897.png)

Because the listening port was updated, this is reflected in the firewall being updated
```
sudo firewall-cmd --add-port=1514/udp --permanent
sudo firewall-dm --reload
```

![1514-firewall-updated](https://user-images.githubusercontent.com/61421800/151106710-9f46e084-3297-416e-ab54-c683655c35c7.png)

Then on web01 the file located at `/etc/rsyslog.d/sec350.conf` was edited to send the logs to graylog now

![update-web01-logs-correct](https://user-images.githubusercontent.com/61421800/151108804-dcb342ba-787d-447e-89e2-3cf88bda7a24.jpg)

Now the logs can be viewed on graylog as well.

![deliverable2](https://user-images.githubusercontent.com/61421800/151108880-7a0115eb-23e8-4ba0-abe3-2894e122ea71.jpg)


## Reflection

One mistake was on web01 I had a typo in the file so none of the authpriv* logs were actually sent. 

 ![web01-file-edited](https://user-images.githubusercontent.com/61421800/151109025-73e126e8-817f-4398-8830-adaa76854b9b.png)

Although I figured that I messed the file up because it wasn't sending ssh messages but I could send test messages. After figuring out that issue, the rest of the lab was fairly simple.
