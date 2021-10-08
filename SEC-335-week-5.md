## Introduction 

In this lab was focused on password guessing. The tools CEWL and rsmangler was used to generate a password list. Then the tool medusa was used to try brute force a web login and ssh. 

- [using CEWL to generate a password list](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#cewl-to-generate-a-password-list)
- [Rsmangler](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#rsmangler) 
- [Brute Password Guessing with Medusa](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#brute-password-guessing-with-medusa)
- [Brute forcing web interface vs ssh](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#brute-forcing-web-interface-vs-ssh)
- [Guessing password for Jim Hoag web interface](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#guessing-password-for-jim-hoag-web-interface)
- [Reflection](https://github.com/ecrawford-0/tech-journal/wiki/SEC-335-week-5#reflection)


## CEWL to generate a password list 

CEWL is a tool which can generate a list of words from a given url. A list was generated for three users. The following command is the `cewl` commands used to pull text down from `10.0.5.21`. Notice the `-d 1` flag, this set the depth to 1 so that CEWL would only pull text from the specified page. The `-w` flag specifies the file in which the text will be outputted to. Finally the `-v` flag makes the output more verbose when running the command and is helpful for troubleshooting.

```
cewl -w joe-passwords-long.txt -d 1 -v http://10.0.5.21/bios/joe
cewl -w devin-passwords-long.txt -d 1 -v http://10.0.5.21/bios/devin  
cewl -w adam-passwords-long.txt -d 1 -v http://10.0.5.21/bios/adam
```
![tech-journal-cewl](https://user-images.githubusercontent.com/61421800/136079116-a8bfc383-1c99-4558-bef9-923bde1ea56a.PNG)


Now that the words were taken the list filtered to that only words beginning with a capital letter. This was because all the passwords were taken from proper nouns. The following grep commands was used.
```
cat joe-passwords-long.txt | grep -o '\<[A-Z][a-z]*\>' > joe-new-passwords.txt
cat devin-passwords-long.txt | grep -o '\<[A-Z][a-z]*\>' > devin-new-passwords.txt   
cat adam-passwords-long.txt | grep -o '\<[A-Z][a-z]*\>' > adam-passwords.txt
```

![tech-journal-grep](https://user-images.githubusercontent.com/61421800/136079350-405bced3-7fb2-4c09-968d-72f24ea89eab.PNG)


The file still has too many words in it. As I ideally only wanted 4-5 words to begin with. So then I manually removed words that I didn't think were going to be in the password. There were several non-proper nouns which I removed first, then I had to use my own judgment to choose words which I thought could be password bases. 


![techjournal-new-passwords](https://user-images.githubusercontent.com/61421800/136115925-e4ff24a1-dd3e-4c48-b8f5-1e3957f14b4f.PNG)

In the case for the `devin` account two files were created that included password lists. 

![devin-possible-passwords](https://user-images.githubusercontent.com/61421800/135736274-e0f853b2-d661-4cba-accd-40571d918de2.PNG)

## Rsmangler 

Rsmangler is a tool which can take a given string and mangles it up. For the purpose of password cracking mangling up passwords can add some simple complexity such as adding numbers and characters. Or even use leet speak to words. One important thing to note about `rsmangler` is that by default all options are enabled, and adding a flag disables the option. The following is the general syntax for `rsmangler` commands
 
```
rsmangler --file [the file to mangle] -[all the options to disable] > [the output file with all the mangled passwords]
```


In the following rsmangler commands passwords were generated which were between 9 and 12 characters long. The `-x` flag specifies the maximum length of a password. While the `-m` flag specifies the minimum password length. Next I disabled generating all the possible permutations with the `--perms`, Next I disabled the option for doubling each word with `--double`. I also disabled reverse words from being generated with `--reverse`. Finally I disable the option for swapping the case of the word with `--swap`. 

```
rsmangler --file joe-new-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > joe-mangled-passwords.txt;

rsmangler --file adam-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > adam-mangled-passwords.txt; 

rsmangler --file devin-new-passwords1.txt -x 12 -m 9 --perms --double --reverse --swap > devin-mangled-passwords1.txt; 

rsmangler --file devin-new-passwords2.txt -x 12 -m 9 --perms --double --reverse --swap > devin-mangled-passwords2.txt  
```
Again since the devin file was split into two both files were mangled with `rsmangler`.

![tech-journal-rsmangler](https://user-images.githubusercontent.com/61421800/136235959-38043ca0-5fa0-4ee6-97c8-cb36ce5dab77.PNG)


## Brute Password Guessing with Medusa 

Now the complete password lists have been created for all the accounts. For the password guessing, the tool `medusa` was used for brute forcing. 
The syntax for medusa commands is the following. 

```
medusa -h [target] -u [username] -P [password list] -M [module to execute]
```

For the module to execute, medusa has several built in modules which can brute force different services such as `http`, `ssh`, `mysql`and more. For this lab only the `http` and `ssh` modules were used. The following commands show medusa brute forcing the target `10.0.5.20` with the users `jeastman`, `dpaden` and `agoldstien` 
 
```
medusa -h 10.0.5.20 -u jeastman -P joe-mangled-passwords.txt -M http
medusa -h 10.0.5.20 -u agoldstien -P adam-mangled-passwords.txt -M http 
medusa -h 10.0.5.20 -u dpaden -P devin-mangled-passwords2.txt -M http 
```

![joe-password-correct](https://user-images.githubusercontent.com/61421800/135651892-776f5ceb-83f5-448c-8bcc-05994d31001a.PNG)
![adam-success-http](https://user-images.githubusercontent.com/61421800/135735107-14d29505-fd18-4864-bc30-058528aee740.PNG)
![devin-password-success](https://user-images.githubusercontent.com/61421800/135736221-2e46038e-513d-4ebb-b574-c82748440b95.PNG)


With these credentials found I could now login to each of these accounts on `10.0.5.20`


![jeastman-web](https://user-images.githubusercontent.com/61421800/136240728-e301a2f4-b706-4dda-84bf-aa272e38a821.PNG)
![2b](https://user-images.githubusercontent.com/61421800/136240706-5514e5d5-399a-4d3f-819c-c10b843d5204.PNG)
![devin-correct](https://user-images.githubusercontent.com/61421800/135736288-3a4e6d80-af2b-4190-9b41-433b528a6501.PNG)

 
## Brute forcing web interface vs ssh

In the previous section it detailed password guessing for the accounts via http. These accounts also have ssh credentials but the process was slightly different. First was that the usernames were slightly different and followed the pattern of `firstname.lastname`. Also the passwords for ssh were different than the web interface. So new password lists were created for the accounts. On top of that guessing ssh passwords take much more time due to ssh tearing down sessions after 3 failed attempts. So most of the guessing took much longer. 


New base word lists were created for the accounts `joe.eastman`,  `devin.paden`, and `duane.dunston`

![ssh-cat](https://user-images.githubusercontent.com/61421800/136242839-6bbd827e-033c-43a4-93ee-7ae6eb2b75b5.PNG)

Next these word lists were mangled with `rsmangler` 

```
rsmangler --file joe-ssh-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > joe-ssh-mangled-passwords.txt;

rsmangler --file devin-ssh-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > devin-ssh-mangled-passwords.txt;

rsmangler --file duane-new-passwords.txt -x 12 -m 9 --perms --double --reverse --swap > duane-ssh-mangled-passwords.txt
```

![rsmangler-ssh-all](https://user-images.githubusercontent.com/61421800/136244000-b67b87fd-9d6e-4885-8bf7-95d40d09bfc6.PNG)


Finally medusa was ran to try guess the passwords. The only difference in syntax was the `ssh` module was specified instead of the `http` module. 
```
medusa -h 10.0.5.20 -u devin.paden -P devin-ssh-mangled-passwords.txt -M ssh   
```
![devin-ssh-success](https://user-images.githubusercontent.com/61421800/135738422-8e0c6b93-d8c9-4b56-94c2-8e87877a2b59.PNG)

```
medusa -h 10.0.5.20 -u joe.eastman -P joe-ssh-mangled-passwords.txt -M ssh   
```
![joe-ssh-success](https://user-images.githubusercontent.com/61421800/135762126-8fb9548e-f852-41da-a5c1-4503bb9953a1.PNG)

```
medusa -h 10.0.5.20 -u duane.dunston -P duane-ssh-mangled-passwords.txt -M ssh   
```
![duane-ssh-success](https://user-images.githubusercontent.com/61421800/135772810-67900bf7-f563-4180-82e2-042fbdb7286a.PNG)

All the accounts can then be logged into as well.

![ssh-logins](https://user-images.githubusercontent.com/61421800/136245037-6d21d934-26de-4525-80bf-d4a09c0f1dea.PNG)



## Guessing password for Jim Hoag web interface 
Next there was one other account for `jhoag`. This account did not have a Bio on 10.0.5.21 like the other accounts to use the words to try guess the password. Although there was a Bio on the college webpage, so I wrote down some words which could possibly be used for a password base. I was originally going to use some kind of python scraper on his Linkedin account, but Linkedin had a policy against using any web scraper on profiles so I decided to not do that. Below is the final word list used, as well as the `rsmangler` command. 

![jim-passwords-info](https://user-images.githubusercontent.com/61421800/135772956-a8c57232-a32f-4432-8e51-9cf2d4241d68.PNG)

After I used medusa to try guess the password, and it was successful in finding the password.

![jim-success](https://user-images.githubusercontent.com/61421800/135772811-6d43e90b-a7f0-41f5-abb2-390e38153581.PNG)

## Reflection

This lab made me realize how easily it was to guess a password and made me think about my own passwords. Luckily for most of my passwords I use a password manager for generating more complex passwords. Although I probably still have a fair amount of weaker passwords since I have so many accounts to different things. So I'll have something to do when I have more free time. Luckily I didn't see any of my weaker passwords in the rockyou.txt file, but I think they should be changed regardless. I think that using my password manager to generate better passwords for everything it could definitely improve my password tradecraft. Hopefully I can use this new password knowledge to better convince other people to also improve their password trade as well. 
