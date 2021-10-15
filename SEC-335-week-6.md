## Introduction

For this lab passwords were cracked by utilizing the /etc/shadow and /etc/passwd and cracking the hashes using several tools such as John the Ripper, hashcat, and even some simple python. 

- [How to Grab Password Hashes](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-6#how-to-grab-password-hashes)
- [The Shadow File](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-6#the-shadow-file)
- [Unshadow](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-6#unshadow)
- [John the Ripper Password Cracking](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-6#john-the-ripper-password-cracking)
- [Hashcat Password Cracking](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-6#hashcat-password-cracking)

## Pre lab work

Before doing any type of password cracking I needed to ssh password for `jim.hoag` as he was apart of the wheel group which meant he had higher privileges compared to all the other uses. So I quickly guessed the ssh password. I used the word `Maine` as the base then used rsmangler to generate possible passwords. Finally medusa was used and successfully found the password.


```
rsmangler --file jim-ssh-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > jim-ssh-mangled-passwords.txt
medusa -h 10.0.5.20 -u jim.hoag -P jim-ssh-mangled-passwords.txt -M ssh  
```

![jim-ssh](https://user-images.githubusercontent.com/61421800/136574529-9c65007a-8fdc-4d8f-a8e6-ec311c28f156.PNG)


## How to Grab Password Hashes

The password hashes are stored in the file `/etc/shadow`. After getting root access to a system it is very easy to read these files. 

![1](https://user-images.githubusercontent.com/61421800/136575032-2bf0e987-73ef-4ddf-a196-286a820b3d1d.PNG)

Although it is also possible to only grab hashes for accounts with passwords to do so run the following command
```
sudo cat /etc/shadow | grep '\$'
```

On the kali machine this found that only the user `champuser` had a password set 

![grep](https://user-images.githubusercontent.com/61421800/137513722-88176382-d3b6-48b2-8391-3930c1d9be58.PNG)


## The Shadow File
The shadow file is a very important file. Most noticeably it holds information on a particular user and their password. Some of the specific information includes the username, hash algorithm, salt, and hash.  


The screenshot below show the the information for the user `donna`. 
- The first field is the username which is `donna`. 
- The second field is the hashing algorithm used in this case it is `$6$` 
- The next field is the hashed password, in this case it is  `dcWhK1FA$4WGnp15wmCJIE4Qn9dl/jbCviuZlUj0N/ILoIXkq4QpoaGaIwxetSEHqXq47yfyfrC6Pr0Zn9Ak.iBZ795fga0`

![tech-journal](https://user-images.githubusercontent.com/61421800/137512456-b16688bd-d8bc-49d3-89eb-5ddd71ab7feb.PNG)



### The hash algorithms 

The hash algorithm is used to take the plaintext password then using the salt and some math it will generate the encrypted password. There are several different hashing algorithms used. The following hashes are as follows

- $1$ - md5
- $2a$ - blowfish
- $2y$ - eksblowfish
- $5$ - sha-256
- $6$ - sha-512 
[Information source](https://linuxize.com/post/etc-shadow-file/)

Each of the different hash algorithms are different md5 is considered a weak hash algorithm since it is older and the encrypted passwords generated are much shorter than using other algorithms 

## Unshadow
The command unshadow is used to combine the contents of `/etc/passwd` and `/etc/shadow`. This is useful as the tool John the Ripper can take files which are the output of the unshadow command. The follow unshadow command was used below.
```
unshadow 3userpasswd.txt 3usershadow.txt > unshadowed.txt
```
![unshadow command](https://user-images.githubusercontent.com/61421800/136579781-273e43f2-bcd4-4757-bc18-299c468c0f04.PNG)

## John the Ripper Password Cracking
John the Ripper is a tool that can crack passwords. Given a text file which includes the contents of `/etc/passwd` and `/etc/shadow` it will try go through and try crack the passwords based on the hash. In the following command the `unshadowed.txt` file is provided which contains the accounts which are going to be cracked. The parameter `-wordlist` is used to specify using a particular word list. 
 
```
john unshadowed.txt -wordlist:/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000000.txt 
```
In the following screenshot the password for donna was found.

![donna-password-found](https://user-images.githubusercontent.com/61421800/136588549-c0ab0f10-5812-420e-90c2-cc25f9d30699.PNG)

After John the Ripper successfully cracked all the passwords they can be viewed with the following command. This is important because once john the ripper cracks a password it won't try to re-crack a password. 
```
john unshadowed.txt --show   
```

![4](https://user-images.githubusercontent.com/61421800/136589494-3848cfc6-d8df-494f-8844-cbfe2203e056.PNG)




## Hashcat Password Cracking

Hashcat is another tool for cracking hashes. It is much faster compared to john the ripper as even running through the entire `rockyou.txt` file it only took 4 minutes in total. 

the following hash cat command was used 
```
hashcat -m 1800 -a 0 -o cracked.txt 3usershadow.txt /usr/share/wordlists/rockyou.txt 
```
Then the following output is displayed. After hashcat is finished it will store all  the cracked hashes in the file called `cracked.txt` As shown it found the password hashes for `liverpool1` and `billybob`
![6](https://user-images.githubusercontent.com/61421800/136591275-8c3b17de-eac3-45af-aa1c-5d0e28135ead.PNG)

## Using python 

A simple python script can also be used to check the hash of a given plaintext password and salt.  

```
cat unshadowed.txt | grep frank  
python -c 'import crypt; print crypt.crypt("liverpool1","$6$xQjSkN3O")'    
```
![5](https://user-images.githubusercontent.com/61421800/136589481-07e7d042-8fe4-453b-858e-94cdc75e28b3.PNG)



## Reflection 

For this lab it went surprisingly easier than previous labs. Although this could have been due to fact that for this lab it didn't require everyone to try brute force a single target at the same time. One thing that slightly tripped me up was when I ran John the Ripper I didn't realize that once it cracked a password it would save the cracked passwords in a separate file. And it would not show the cracked passwords again when running the command again. Although once I realized what was going on It made more sense.
