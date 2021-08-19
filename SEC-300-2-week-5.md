# Introduction


## Secure Remote Access with SSH
- there is a ssh server such as a raspberry pi or linux machine setup on the network for remote access. There needs to be logon with keys to allow you to connect to the network where ever on the planet you are.

First install puTTYGen. This program will be used to generate a public-private keypair. Make sure to generate a RSA key with bit size of 4096. 

![putty-key-gen-settings](https://user-images.githubusercontent.com/61421800/129804367-96f4f975-3e47-4438-9b66-89d0d8a6da2e.PNG)

Then click generate, make sure to move the mouse around randomly in the box as PuttyGen specified. After you should get a similar screen. Make sure to add a key passphrase as well.

![putty-key-gen-settings-2](https://user-images.githubusercontent.com/61421800/129805133-c3b038ed-bad8-4931-8bb9-b0ce9814e283.PNG)

Finally save the public and private key. 

![keys-saved](https://user-images.githubusercontent.com/61421800/129806380-8d8db741-c828-4234-b93b-94cee9263440.PNG)

Currently the private key is in a format used by PuTTY. Click `Conversions`, then save the key. Next copy the public key to the ssh server. On the ssh server check to see if there is an ssh directory. If there isn't then create one with the command.

```
mkdir .ssh
```

Next change the permissions of the folder with the command.  
```
chmod 700 .ssh/
```

Then under the `.ssh/` directory create a file called authorized_keys2
```
nano .ssh/authorized_keys2
```
Paste the public key, and make sure it is on one line. 

For another measure of safety make sure that only the user can read the key with the command
```
chmod 600 .ssh/authorized_keys2
```

Next edit a putty session. Go to Connection -> SSH -> Auth -> Browse to the private key and add the appropriate path to the key. 
 
![private-key](https://user-images.githubusercontent.com/61421800/129807770-b2ad9909-be50-4270-b1e9-c17abebf0277.PNG)

Then when logging in with keys it will ask for the private key's passphrase.

![private-key-pass-asked](https://user-images.githubusercontent.com/61421800/129808059-ad5e4ee2-3cbd-46b4-be18-22a25e2320bb.PNG) 

## SSH tunneling 

Once a client connects to the ssh server that same ssh connection can be used as a tunnel and any host the ssh server has access to the client can also reach. This can protect any number of hosts on the same network of the ssh server.  To create a tunnel on putty from the SAME session which is opened right click and select `change settings` -> SSH -> Tunnels. Then add any source port which is needed as well as the ip address of the destination. Also the source port can't already be in use. 

![tunnel](https://user-images.githubusercontent.com/61421800/129809264-0cc5300c-2b4f-4315-8627-3b027cbb4b76.PNG)
 
After Click `Add` and `Apply`

There can be as many tunnels added to an existing session, so SSH can be a very powerful tool. These tunnels can also be saved so whenever the SSH session is started it will also open up the tunnels which is very handy. One thing that is needed to connect from remote host to network is that dynamic dns is needed. Check to see if the router has a dynamic dns feature if so sign up for one of their services. Otherwise a client will be needed. [noip.com](https://www.noip.com/free) is good one.

## Cron Primer

Cron is a program which can run scheduled tasks. Good for running automated processes and is the linux equivalent of windows Task scheduler. To see check to see if there are any crontabs use the following command 
```
crontab -l
```

![crontab-l](https://user-images.githubusercontent.com/61421800/129980406-80b169fa-d306-46a5-ab89-fb8d7325f873.PNG)

To edit the crontab run the following command 
```
crontab -e
```
The screenshot below shows the crontab file, currently nothing will really happen with this file.
![crontab-e](https://user-images.githubusercontent.com/61421800/129980632-a3de1498-0a99-4866-8189-de06d1667a5f.PNG)


To run crontab run the following command
```
crontab /etc/crontab
```

In the cron.hourly directory it will run scripts will run every hour and in cron.daily, it will run every daily at a specified time in twenty four hour time format. Then cron.monthly will run scripts on the first day of the month. Note that these files need to be executable within the directory `(chmod +x)`.   