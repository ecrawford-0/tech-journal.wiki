## Introduction

This is the first milestone, I followed directions up to chapter 2 from the [linux from scratch guide](https://www.linuxfromscratch.org/lfs/view/stable-systemd/)

- [Build Environment](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#build-environment)
- [Verifying Host System Requirements with check-version.sh script](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#verifying-host-system-requirements-with-check-versionsh-script)
- [Creating a new partition](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#creating-a-new-partition)
- [Creating a filesystem on the partition](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#creating-a-file-system-on-the-partition)
- [Setting the $LFS variable](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#setting-the-lfs-variable)
- [Mounting the new partition](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#mounting-the-new-partition)
- [Notes](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-1/#notes)
- [🏠 home](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch/)
## Build Environment

I utilized VMware Workstation pro version 15.5 and created an xubuntu version 20.04.5 machine. Below are all the specifications:

- Host machine: Windows 11 on Surface Book 2
- Virtualization Software: VMware Workstation 15 Pro Version version 15.5.6 build-16341506
- LFS Build: [Version 11.2-systemd](https://www.linuxfromscratch.org/lfs/view/stable-systemd/)

 mothership build (vm called SYS-300)
  - 4.9 GB of RAM
  - 2x 30GB Disks (60 GB in total)
    - second disk called SYS-300-0.vmdk
    - xubuntu 20.04.5

![image](https://user-images.githubusercontent.com/61421800/196050858-e27d6a1a-0f08-496a-8d94-766fd127b36c.png)

After I let xubuntu finish installing and made sure I could login to the machine

![image](https://user-images.githubusercontent.com/61421800/196051499-ec217137-5654-41b0-b148-88e13d8c8915.png)


## Verifying Host System Requirements with check-version.sh script

Next I ran the following commands to update my machine
```
sudo apt update
sudo apt upgrade
```

Next I ran the following command which creates a bash script to check that the machine has all the correct components to install linux from scratch 

```
cat > version-check.sh << "EOF"
#!/bin/bash
# Simple script to list version numbers of critical development tools
export LC_ALL=C
bash --version | head -n1 | cut -d" " -f2-4
MYSH=$(readlink -f /bin/sh)
echo "/bin/sh -> $MYSH"
echo $MYSH | grep -q bash || echo "ERROR: /bin/sh does not point to bash"
unset MYSH

echo -n "Binutils: "; ld --version | head -n1 | cut -d" " -f3-
bison --version | head -n1

if [ -h /usr/bin/yacc ]; then
  echo "/usr/bin/yacc -> `readlink -f /usr/bin/yacc`";
elif [ -x /usr/bin/yacc ]; then
  echo yacc is `/usr/bin/yacc --version | head -n1`
else
  echo "yacc not found"
fi

echo -n "Coreutils: "; chown --version | head -n1 | cut -d")" -f2
diff --version | head -n1
find --version | head -n1
gawk --version | head -n1

if [ -h /usr/bin/awk ]; then
  echo "/usr/bin/awk -> `readlink -f /usr/bin/awk`";
elif [ -x /usr/bin/awk ]; then
  echo awk is `/usr/bin/awk --version | head -n1`
else
  echo "awk not found"
fi

gcc --version | head -n1
g++ --version | head -n1
grep --version | head -n1
gzip --version | head -n1
cat /proc/version
m4 --version | head -n1
make --version | head -n1
patch --version | head -n1
echo Perl `perl -V:version`
python3 --version
sed --version | head -n1
tar --version | head -n1
makeinfo --version | head -n1  # texinfo version
xz --version | head -n1

echo 'int main(){}' > dummy.c && g++ -o dummy dummy.c
if [ -x dummy ]
  then echo "g++ compilation OK";
  else echo "g++ compilation failed"; fi
rm -f dummy.c dummy
EOF

bash version-check.sh
```

After running it my machine was missing several dependencies, and `/bin/sh` was not pointing to bash

![image](https://user-images.githubusercontent.com/61421800/196051740-94105def-702d-47c4-8c25-3723ea871e46.png)

First I installed the missing dependencies with the following commands
```
sudo apt install gawk gcc g++ m4 make bison texinfo
```
To fix the error where `/bin/sh` not pointing bash I ran the following command
```
sudo dpkg-reconfigure dash
```
![image](https://user-images.githubusercontent.com/61421800/196052305-3e7ab11b-2816-4171-892b-0dc8b607fbf0.png)

The `No` option was selected 

![image](https://user-images.githubusercontent.com/61421800/196052341-8efdce17-e028-4fb6-b6ba-8af4b389e87a.png)

The check-version script was run again. TAll the issues have been fixed and there were no issues. 

![image](https://user-images.githubusercontent.com/61421800/196052403-2e547de1-c21a-4d49-9c1a-153c593da9fd.png)

## Creating a new partition

`/sda` will be partitioned 

![image](https://user-images.githubusercontent.com/61421800/196052859-db3ac662-421c-4a3c-92f2-4f6514a2bffd.png)

cfdisk was used for creating the partitions

![image](https://user-images.githubusercontent.com/61421800/196053472-e595c632-b637-4b5b-8f64-f69fe8b0a30b.png)
- /dev/sda1 was for the grub bios partition
- /dev/sda2 was for the boot partition
- /dev/sda3 was for the root partition
- /dev/sda4 was for the home partition
- /dev/sda5 was for the swap partition

the disk partitions were then written to the disk

![image](https://user-images.githubusercontent.com/61421800/196053713-d284f62e-715f-4d8a-82e5-0e1c3e28962b.png)

## Creating a file system on the partition

Next a file system is created on the partitions created.

An ext2 filesystem was created and labeled on /dev/sda2 
```
mkfs.ext2 /dev/sda2 -L boot-partition
```
An ext4 filesystem was created and labeled on /dev/sda3 and /dev/sd4
```
mkfs.ext4 /dev/sda3 -L root-partition 
mkfs.ext4 /dev/sda4 -L home-partition
```
The swap partition was finally formatted and labeled
```
mkswap /dev/sda -L swap-partition
```
![image](https://user-images.githubusercontent.com/61421800/196054810-7a9ae340-ea77-43ec-b1a1-553113e93baf.png)

## Setting the $LFS variable
A new directory called LFS was created in /mnt by the root user.

![image](https://user-images.githubusercontent.com/61421800/196055313-e284cb82-50e5-45ad-b8bb-8d9fb1d6b563.png)

the .bashrc file for the root user was added to include the following line at the bottom.
```
export LFS=/mnt/lfs
```
The .bashrc file was updated with the following command 
```
source .bashrc
```
![image](https://user-images.githubusercontent.com/61421800/196055373-67e64a48-926c-4a49-b952-c79d288051d2.png)

The one other normal user also had the LFS variable added to the .bashrc file

![image](https://user-images.githubusercontent.com/61421800/196055488-3b4fa520-0951-4c68-89b3-fa1105f5fc73.png)

 
![image](https://user-images.githubusercontent.com/61421800/196055505-3e55d131-bfc6-471e-864e-36d27410509d.png)

## Mounting the new partition
The root filesystem can now be mounted using the following commands

```
mkdir -pv $LFS
mount -v -t ext4 /dev/sda3 $LFS
```
![image](https://user-images.githubusercontent.com/61421800/196055596-ec5140cb-5ea3-4322-8999-06943ee2ba1a.png)

The Home directory was also mounted using the following commands
```
mkdir -v $LFS/home
mount -v -t ext4 /dev/sda4 $LFS/home
```

![image](https://user-images.githubusercontent.com/61421800/196055963-6d937ed8-8a30-4ca5-bb19-e26451f3a674.png)

### Automatically Mounting Partitions after reboot

When the vm is shutdown or rebooted the partitions will need to be remounted. To make it so the partitions are mounted upon reboot the /etc/fstab file was edited to have the following lines at the end

```
/dev/sda3       /mnt/lfs        ext4    defaults        1       1
/deb/sda4       /mnt/lfs/home   ext4    defaults        1       1
```

![image](https://user-images.githubusercontent.com/61421800/196056257-13b0d22b-62da-47a0-b6cb-f56f5631d2c7.png)


## Notes 

Upon rebooting the machine, the host boot partition changed back to sda, but the partitions created for the LFS machine did not seem to be affected. The /etc/fstab file was updated to reflect these changes 

![image](https://user-images.githubusercontent.com/61421800/196057060-e8887b3d-9037-4c7d-bc8c-7a15b7361469.png)

![image](https://user-images.githubusercontent.com/61421800/196057103-6e16c1cd-9577-464d-84de-b7352c60cec2.png)

[🏠 home](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch/)