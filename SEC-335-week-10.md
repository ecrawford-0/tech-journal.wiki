## Introduction
For this lab the `find` command was used to locate files with certain permissions set which could be leveraged by a pentester.

First a `c` program  was created using the following 
```
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;
 
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {  puts ("Error");
     exit (EXIT_FAILURE);
  }
}
```
This file was saved as `effective_user.c`. This will print out who the effective user is when running a command. After the program needs to be compiled with gcc and can be run as effective_user. In the screenshot below the `effective_user` program is run, first it is run as champuser. But then when running it as sudo the effective user is root.
 
![1](https://user-images.githubusercontent.com/61421800/141505118-eddd8046-4777-4c3e-a134-87fa7aa9ce27.PNG)

Next the owner of `effectice_user` was changed from champuser to root with the following command 
```
sudo chown root:root effective_user 
```
After the effective_user program was made into a suid binary program with the command 
```
sudo chmod u+s effective_user
```
Now when this program is run it will run with root privileges.

![3](https://user-images.githubusercontent.com/61421800/141505121-37344d09-543b-490c-b26f-a393aac8ccf1.PNG)

Finding programs with this elevated privileges can be very helpful for a pen tester. In order to search for these files the following command can be used 
```
find / -perm -u=s -type f 2>/dev/null
```

![4](https://user-images.githubusercontent.com/61421800/141505122-2f055639-1cca-4cc2-a91c-c615a53c222a.PNG)

On the rocky server this exact command can be used to find the custom suid program located in `/usr/bin/sec335customsuidprogram`


![5](https://user-images.githubusercontent.com/61421800/141505124-6f1f95aa-8bb9-40a2-960e-88c71e875a8d.PNG)


Next another permission which can be helpful to filter for is all files writable by the `other` groups/users which basically means everyone else. Again a test file is placed in the /etc directory. Then to find these files the following command is used
```
find /etc -perm -o=w -type f 2>/dev/null
```

![6](https://user-images.githubusercontent.com/61421800/141505125-e2316443-bbf5-4215-ad97-1a5952ba79f7.PNG)


Again this can be used to find a particular file on the rocky server. Although the find command will need extra parameters since there will be many writable files which aren't exactly useful for a pentester. 

```
find / -not -path "/proc/*" -not -path "/sys/*" -type f -perm -o=w 2>/dev/null
```

![find-obvious](https://user-images.githubusercontent.com/61421800/142363257-338f7e90-3e09-4814-a26f-9d1d8c330abe.PNG)
