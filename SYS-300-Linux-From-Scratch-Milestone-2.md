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

## Chapter 4

## Chapter 5