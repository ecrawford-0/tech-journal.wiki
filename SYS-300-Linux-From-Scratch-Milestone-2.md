## Introduction 

The following will cover chapters 3 - Packages and Patches, 4 - Final Preparations, and 5 - Compiling a Cross-Toolchain of the Linux From Scratch version 11.2 systemd [documentation](https://www.linuxfromscratch.org/lfs/view/stable-systemd/)

## Chapter 3

First a directory for sources was created as the root user
```
mkdir -v $LFS/sources
```
![image](https://user-images.githubusercontent.com/61421800/198328300-67ea3bd1-9340-45a1-b4e5-449f912ba4d5.png)

Next the directory was made "sticky" which would make it so that even if multiple users have write permission, only the owner can delete the file.

```
chmod -v a+wt $LFS/sources
```

![image](https://user-images.githubusercontent.com/61421800/198328947-54685fc5-904c-4048-b7b3-5c5b6d3d989c.png)

A file called `wget-list-systemd` was created and the urls from the [LFS files mirrors listed](https://www.linuxfromscratch.org/lfs/view/stable-systemd/wget-list-systemd) were copied to the new files 

![image](https://user-images.githubusercontent.com/61421800/198643420-3138f607-cf04-4244-98f2-5b2ce0cab12f.png)

There were two files changes because of security flaws, python 3.10.7 was installed instead of python 3.10.6

![image](https://user-images.githubusercontent.com/61421800/198659368-c56878db-4023-47b9-9a3a-27f75cb2ba7f.png)

And expat-2.5.0 was used instead of expat-2.4.8 due to security flaws

![image](https://user-images.githubusercontent.com/61421800/198662638-d7e99a35-fe11-49b3-8a5b-db833eec4add.png)



All packages and patches were installed with the following command

```
wget --input-file=wget-list-systemd --continue --directory-prefix=$LFS/sources
```

## Chapter 4

## Chapter 5