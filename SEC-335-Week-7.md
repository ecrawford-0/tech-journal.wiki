## Introduction
For this lab another new machine called `pippin.shire.local` was added and exploited. 

- [Finding the target with an ping sweep](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#finding-the-target-with-an-ping-sweep)
- [Service and application detection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#service-and-application-detection)
- [Remote Code execution by uploading a file to ftp server](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#remote-code-execution-by-uploading-a-file-to-ftp-server)
- [Searching the file system](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#searching-the-file-system)
- [Gaining user-level access](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#gaining-user-level-access)
- [Password cracking phase](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#password-cracking-phase)
- [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-Week-7#reflection)

## Finding the target with an ping sweep
This time there was no ip address given of the new target, so first a ping sweep with nmap was used. 

First an nmap scan was performed on the entire 10.0.5.X network and the `-sP` was run to run a simple ping to all the hosts to check which ones were up. 
```
nmap -sP 10.0.5.0-254
```
![nmap-ping](https://user-images.githubusercontent.com/61421800/138471743-b2fc5363-6fa4-4c07-83b9-ebbd581e1563.PNG)

The new IP which stood out was `10.0.5.25`, I ran an nslookup on this host to verify that if this was `pippin.shire.local`

```
nslookup 10.0.5.25 19.0.5.22
```

![nslookup](https://user-images.githubusercontent.com/61421800/138471354-91c7b3c2-e5a9-4b3c-b2f7-98d5a34a9d75.PNG)

## Service and application detection

Luckily this was the correct target, so I proceeded to run an nmap scan with -sV to check for version info of applications and services

![deliverable1](https://user-images.githubusercontent.com/61421800/138471078-8ebac3d5-3251-4f34-b54e-64702bded217.PNG)

From the scan there were there services on this machine ftp, ssh, and http. Next all the services were checked/connected to.

For testing http the web browser was to navigate to the ip and it appeared that the apache server was running a media wiki page 

![pipin-web](https://user-images.githubusercontent.com/61421800/138473659-144eb20e-f163-4831-91dc-53f47499529f.PNG)

Next I tried to connect to the machine with ssh. 
 
![ssh-try](https://user-images.githubusercontent.com/61421800/138473673-37ab95af-48ef-48cb-98f5-b33dfcf4a17b.PNG)

Finally I tested connection to the ftp service

![ftp-connect](https://user-images.githubusercontent.com/61421800/138474866-2b03975c-2f7a-4587-a61c-b4c3b0a7752c.PNG)

## Remote Code execution by uploading a file to ftp server

Next I did some quick research on all the services and I noticed that the ftp service was running a very old version. So I then began to try exploit the service. First I found that if misconfigured, anonymous logins could be allowed on an ftp service, so I ran the nmap ftp-anon script to check if anonymous logins are allowed or not.

```
nmap --script=ftp-anon 10.0.5.25
```

![nse-ftp-anon](https://user-images.githubusercontent.com/61421800/138485773-72107fde-6a42-4c44-9bfe-61b2f4008c8c.PNG)

In the screenshot there was one folder called upload and it was NSE writable. I then navigated to the directory and uploaded a file called emily-test.txt to this folder 

![put-emily-file](https://user-images.githubusercontent.com/61421800/138488413-82d8f0f3-7ff0-4dd5-a3df-e1701aab8e77.PNG)

This file can also be viewed when browsing to the `uploads` file.


![web-test-file-uploaded](https://user-images.githubusercontent.com/61421800/138490444-8a413cdd-6a9f-4486-90bc-00762e0d49b9.PNG)

The next step was to get remote code execution on this machine to do so a reverse shell was utilized. The particular script was taken from the using [pentestmonkey](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell). Although the IP and port were changed to match the target system. When testing the shell, it didn't seem to work. As it said that the connection refused. 
![webshell-refused](https://user-images.githubusercontent.com/61421800/138978364-95d3a954-26e5-4183-8802-4ea13d331d93.PNG)

Next I tried to use a different script and for the other assignment a webshell is available, so I tried to use that on `shire` to see if it would work. Luckily this script did work and I was able to get the contents of `/etc/passwd`. 

![put-reverse-shell](https://user-images.githubusercontent.com/61421800/138978181-d26a7427-596a-4543-b4ce-7ebbf23112cd.PNG)

I also noticed that there was the user `peregrin.took` and `range-deployer` which could be a useful account to try target to get user-level access to the machine. 

![cat-etc-passwd](https://user-images.githubusercontent.com/61421800/138979668-de98b6d0-def6-4cd2-8fd0-4da660a2c75b.PNG)

## Searching the file system 
Next I tried to see what else was on the machine. First I went to the root directory and noticed that even as the apache user I could freely view many files which could be helpful for gaining intel.

![root-directory](https://user-images.githubusercontent.com/61421800/139107197-33962158-d0a6-4f8d-a8c9-d81031a5b736.PNG)

Next I checked the mailbox on the system, but I couldn't access anything inside.

![mail-boxes-found](https://user-images.githubusercontent.com/61421800/139103106-c1db5052-0df9-4ea9-b476-b2aaef3adee1.PNG)

Next I found that media wiki was running version 1.32

![media-wiki-found](https://user-images.githubusercontent.com/61421800/139103124-1555e142-d554-4fd5-b546-c5bb0da4ffc4.PNG)

I was also able to list out all the services running on the system. I also saw that mariadb was being used.

![service-list](https://user-images.githubusercontent.com/61421800/139103137-8a531bce-f582-41af-a492-85cdd74fd490.PNG)

Next I finally went back to the web root directory, and had permission to view any of the files.

![html-file](https://user-images.githubusercontent.com/61421800/139107134-cb4b160a-6235-4a4e-a075-b8921bbefd38.PNG)

One of the files which stook out was the `LocalSettings.php` file, so I downloaded it to my kali machine with curl to further inspect the file.

![download-local-settings](https://user-images.githubusercontent.com/61421800/139107169-3f44a452-04c9-4cf8-a7d3-ae7a22ef0106.PNG)

In the file there was info for the database, and included the root credentials to sign into the database.

![local-settings-info](https://user-images.githubusercontent.com/61421800/139107184-7b6ee7f4-ced2-4100-b3d2-57b36870aefc.PNG)

## Gaining user-level access

From the previous credentials I tried to login to the `peregrin.took` user and it succeeded.

![ssh-login](https://user-images.githubusercontent.com/61421800/139152648-0add6681-0a40-4e94-be16-18c76263e2b6.PNG)

Then I printed out the contents of the `user-flag` file

![found-user-flag](https://user-images.githubusercontent.com/61421800/139152666-87f5b4b2-62a8-4427-8415-71e8521a8fd2.PNG)

From earlier there was the mariadb service being used found earlier and so after getting direct user level access to the system, I signed into the database. I searched from the `maria_db` database and found the `Admin` account along with a hashed password.

![user-table](https://user-images.githubusercontent.com/61421800/139153126-9a106d46-f74e-4e06-b457-4234a1ae978e.PNG)

## Password cracking phase

With the given password found from the database it could be used and decrypted. First the value was copied and pasted into a new file, then I created a copy of the file and removed the first section of the hash which was `:pbkdf2:`. So the final result was `sha512:30000:RjELMZH8kG0rs+qSJkmMnQ==:7vGhAdzcOMmRPW/MEoMlF+SJ68zJy+FQ5SFpmuGGJt1erhLunw9/ecHTAxXue+7xlnW7nHyB9AbBkLWNA1c6cw==
`

![hash-file-used](https://user-images.githubusercontent.com/61421800/139268874-97707505-040b-4635-92c2-1ce1d957edb0.PNG)


Also the password starts with the lowercase letter `p` so the `rockyou` password list was trimmed to reflect this. The following command was used to create a word list that started with the letter `p`
```
cat /usr/share/wordlists/rockyou.txt | grep "\bp" > rockyou-p.txt
```

![word-list](https://user-images.githubusercontent.com/61421800/139153824-07475c15-c744-4d50-8b88-f7139096231d.PNG)

Next with the correctly formatted file and wordlist hashcat was used to try crack this account.
```
hashcat -m 12100 admin-pass.txt -o cracked-admin-pass.txt -w 4 -a 0 rockyou-p.txt
```
![cracked-admin-password](https://user-images.githubusercontent.com/61421800/139154281-590acf9d-0884-4d7e-950b-793efb00ae94.PNG)

From netcat it was able to find crack the hash which was found to be `palentir`. Finally with this password I sshed into the machine using the root user and the `palentir` user. 

![root-login](https://user-images.githubusercontent.com/61421800/139155931-b34e0a52-3883-4c62-9891-29ba24c45f20.PNG)

## Reflection

I think one of the most difficult parts of this lab was differentiating between useful information vs non useful information. Or trying to get in through a much more difficult way. For example when looking for getting user level access to the target, after I found the `$wgDBuser` and `$wgDBpassword` I thought that I should try to try access the mysql database from my host machine remotely and login with the found credentials. Then navigate the database and possibly find information on other user accounts to get into the mediawiki page. Then browse around to see if I could find information for the local accounts. Then I realized it wasn't even possible to connect to mysql service from a remote host. I looked to the hint #2 video and saw that the `peregrin.took` account was logged in and tried using the credentials from the database file and it worked. Also made the mistake of running hashcat from the class vm provided on vcenter which was very slow, plus I accidently pressed `q` about an hour in of cracking, so I decided to try run hashcat on the kali machine created in the floating lab and it only took 27 minutes in total. 

As for the mistakes make by the system administrators for the pippin machine there were severa. The first was for using an old version of vsftpd and it even allowed anonymous logins. Then on top of that these anonymous users could upload folders to the ftp service. To fix this first update vsftp to the current version. Next disable anonymous logins although and only allow authenticated users to upload files to to ftp server.

Another mistakes was reusing passwords. I didn't even originally think to try passwords from one account to another because I thought they would all be unique, but this flaw enabled me to get user level access in the first place. For remedying this, not repeating passwords is an easy step with little technical requirements. 

Finally another issue was allowing the root user to be directly logged in via ssh. This should have been disabled entirely. As it could have been possible for someone to directly brute for the root user's login without even going through all the steps performed in the lab.


