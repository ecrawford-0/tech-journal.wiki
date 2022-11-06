## Introduction 

The following will cover chapters 3 - Packages and Patches, 4 - Final Preparations, and 5 - Compiling a Cross-Toolchain of the Linux From Scratch version 11.2 systemd [documentation](https://www.linuxfromscratch.org/lfs/view/stable-systemd/)
- [Chapter 3](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#chapter-3)
   - [Create sources directory](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#create-sources-directory)
   - [Install all packages](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#install-all-packages)
   - [md5 checksums](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#md5-checksums)
- [Chapter 4](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#chapter-4)
   - [directory hierarchy](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#directory-hierarchy)
   - [LFS user created](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#lfs-user-created)
   - [LFS bash_profile](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#lfs-bash_profile)
   - [SBUs](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2/#sbus)
- [Chapter 5](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#chapter-5)
  - [GCC Compiling 12.2.0 - pass 1](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#gcc-compiling-1220---pass-1)
  - [Linux 5.19.2 API Headers](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#linux-5192-api-headers)
  - [Glib-2.36](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#glibc-236)
  - [Libstdc++ from GCC-12.2.0](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#libstdc-from-gcc-1220)
 - [Milestone 2 check](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-2#milestone-2-check)


## Chapter 3
### Create sources directory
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

### Install all packages
A file called `wget-list-systemd` was created and the urls from the [LFS files mirrors listed](https://www.linuxfromscratch.org/lfs/view/stable-systemd/wget-list-systemd) were copied to the new files 

![image](https://user-images.githubusercontent.com/61421800/198643420-3138f607-cf04-4244-98f2-5b2ce0cab12f.png)

There were two files changes because of security flaws, python 3.10.7 was installed instead of python 3.10.6

![image](https://user-images.githubusercontent.com/61421800/198659368-c56878db-4023-47b9-9a3a-27f75cb2ba7f.png)

And expat-2.5.0 was used instead of expat-2.4.8 due to security flaws

![image](https://user-images.githubusercontent.com/61421800/198662638-d7e99a35-fe11-49b3-8a5b-db833eec4add.png)

Here is a [link](https://raw.githubusercontent.com/ecrawford-0/tech-journal/master/LFS/milestone-2/wget-list-systemd) to a file to download, files were updated as of 10/28/22

All packages and patches were installed with the following command

```
wget --input-file=wget-list-systemd --continue --directory-prefix=$LFS/sources
```


After the files were all downloaded there was one package was not downloaded

![image](https://user-images.githubusercontent.com/61421800/198691987-302ad215-57d3-4dfb-a8bc-e16bf014ff4e.png)

It appeared that zlib was not found/installed. It appears there was a new version of zlib, so 1.2.12 does not exist anymore. Instead there is version 1.2.13.

![image](https://user-images.githubusercontent.com/61421800/198691874-2ea01d21-d452-4a9a-86f9-afd7cfcbd914.png)

Version 1.2.13 of zlib was downloaded

![image](https://user-images.githubusercontent.com/61421800/198694600-a0103c7d-270a-426e-98c2-6f44f61a997a.png)


### md5 checksums 

A new file called md5sums was created in `$LFS/sources`. [Here](https://raw.githubusercontent.com/ecrawford-0/tech-journal/master/LFS/milestone-2/md5sums) is a link to the contents of the file, these are updated to reflect the new package versions of python, zlib, and expat, and everything should be clean.

![image](https://user-images.githubusercontent.com/61421800/198711738-fc5c1554-a064-4621-a9a2-a08c1c83bf0f.png)

![image](https://user-images.githubusercontent.com/61421800/198697581-1397a74c-f444-46b8-b801-508f10d558fb.png)

![image](https://user-images.githubusercontent.com/61421800/198714183-b3a5a581-88f9-441d-a3ed-206112415ace.png)

![image](https://user-images.githubusercontent.com/61421800/198710055-156d3fb6-572d-4c9a-9920-71989b85cf37.png)


Finally when everything is fixed, the following is run to make sure all the other packages are clean.

```
pushd $LFS/sources
  md5sum -c md5sums
popd
```

![image](https://user-images.githubusercontent.com/61421800/198714342-e675d8df-953e-4229-85cb-5f000756dfa6.png)

## Chapter 4

### directory hierarchy 

Next a limited file directory hierarchy was created using the following command as root

```
mkdir -pv $LFS/{etc,var} $LFS/usr/{bin,lib,sbin}

for i in bin lib sbin; do
  ln -sv usr/$i $LFS/$i
done

case $(uname -m) in
  x86_64) mkdir -pv $LFS/lib64 ;;
esac
```
![image](https://user-images.githubusercontent.com/61421800/198715565-03732bb5-3b69-474e-b181-83d35646fe66.png)

A tools directory was also created for later use

```
mkdir -pv $LFS/tools
```
![image](https://user-images.githubusercontent.com/61421800/198715628-b8c39d86-fc9c-46f3-af23-a3de88a2aae9.png)


### LFS user created 

Next the LFS user was created, and their password was set
```
groupadd lfs
useradd -s /bin/bash -g lfs -m -k /dev/null lfs
passwd lfs
```

![image](https://user-images.githubusercontent.com/61421800/198840896-13af0085-1f9c-4078-8818-bf3eecf53b5e.png)

Then the lfs user was given full access to all the directories under `$LFS`

```
chown -v lfs $LFS/{usr{,/*},lib,var,etc,bin,sbin,tools}
case $(uname -m) in
  x86_64) chown -v lfs $LFS/lib64 ;;
esac
```

![image](https://user-images.githubusercontent.com/61421800/198840979-94e4da19-c261-4ff8-95fb-47be7a5337ee.png)



### LFS bash_profile
While logged in as the lfs user, the `bash_profile` and `.bashrc` file was created
```
cat > ~/.bash_profile << "EOF"
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
EOF
```

```
cat > ~/.bashrc << "EOF"
set +h
umask 022
LFS=/mnt/lfs
LC_ALL=POSIX
LFS_TGT=$(uname -m)-lfs-linux-gnu
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=$LFS/tools/bin:$PATH
CONFIG_SITE=$LFS/usr/share/config.site
export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
EOF
```
![image](https://user-images.githubusercontent.com/61421800/198841497-bac171e4-bd6a-4d6e-bd0d-18a11d106425.png)

The file at `/etc/bash.bashrc` has the potential to modify the LFS user's environment and impact the building of critical package, and so the file was renamed so it wouldn't impact the build process. 

```
[ ! -e /etc/bash.bashrc ] || mv -v /etc/bash.bashrc /etc/bash.bashrc.NOUSE
```

![image](https://user-images.githubusercontent.com/61421800/198841671-a8e863b4-de3a-4a5f-958d-eae0d5b9ab3e.png)
The changes were applied from the `source_profile`
```
source ~/.source_profile
```
### SBUs

The following will make it so when the make program runes it will try to use 4 processors which will speed up the compilation time.
```
export MAKEFLAGS='-j4'
```

## Chapter 5

Binutils-2.39 pass 1

First extract the binutils. The LFS user performed the following commands

```
tar -xf binutils-2.39.tar.xz 
cd binutils-2.39
```

Then another build directory was created 
```
mkdir -v build
cd build
```

The following command was run to configure, make, and install binutils. For this setup 1SBU was equal 4m9.165s. 
```
time { ../configure --prefix=$LFS/tools \
              --with-sysroot=$LFS \
              --target=$LFS_TGT   \
              --disable-nls       \
              --enable-gprofng=no \
              --disable-werror 
&& make && make install; }

```

![image](https://user-images.githubusercontent.com/61421800/198845047-2447d44e-09b2-432a-8751-e969cd9619ea.png)

### GCC compiling-12.2.0 - pass 1

First unzip GCC and move the the new directory
```
tar -xf gcc-12.2.0.tar.xz 
cd gcc-12.2.0
```
Several packages built into GCC need to be unzipped and renamed so that the GCC build process will automatically use them
```
tar -xf ../mpfr-4.1.0.tar.xz
mv -v mpfr-4.1.0 mpfr
tar -xf ../gmp-6.2.1.tar.xz
mv -v gmp-6.2.1 gmp
tar -xf ../mpc-1.2.1.tar.gz
mv -v mpc-1.2.1 mpc
```

![image](https://user-images.githubusercontent.com/61421800/198845421-b91e9e82-e9fe-4ee5-9861-2391065fbbb3.png)

Then set the default directory name for he 64-bit libraries to "lib"

```
case $(uname -m) in
  x86_64)
    sed -e '/m64=/s/lib64/lib/' \
        -i.orig gcc/config/i386/t-linux64
 ;;
esac
```
![image](https://user-images.githubusercontent.com/61421800/198845498-264d3aad-ffd9-44cb-a557-e580e24f81d2.png)

Finally a dedicated build directory for GCC was created
```
mkdir -v build
cd       build
```
Then GCC was compiled, and installed 
```
time { ../configure                  \
    --target=$LFS_TGT         \
    --prefix=$LFS/tools       \
    --with-glibc-version=2.36 \
    --with-sysroot=$LFS       \
    --with-newlib             \
    --without-headers         \
    --disable-nls             \
    --disable-shared          \
    --disable-multilib        \
    --disable-decimal-float   \
    --disable-threads         \
    --disable-libatomic       \
    --disable-libgomp         \
    --disable-libquadmath     \
    --disable-libssp          \
    --disable-libvtv          \
    --disable-libstdcxx       \
    --enable-languages=c,c++ && make && make install;}
```
The total time was 45 minutes

![image](https://user-images.githubusercontent.com/61421800/198847520-80f8287d-8f14-45a0-80c0-b8d2d8410a54.png)


After GCC was finished it installed internal system headers, one called `limits.h`. During the initial build GCC `limits.h` did not exist. Now create a full version of the internal headers using the following command. 
```
cd ..
cat gcc/limitx.h gcc/glimits.h gcc/limity.h > \
  `dirname $($LFS_TGT-gcc -print-libgcc-file-name)`/install-tools/include/limits.h
```

![image](https://user-images.githubusercontent.com/61421800/198848225-9fceb7ba-b996-416d-9127-6f6a0fca48fd.png)

### Linux 5.19.2 API Headers

Extract the linux-5.19.2 package
```
tar -xf linux-5.19.2.tar.xz 
cd linux-5.19.2
```
Then make sure there aren't stale files embedded in the package first
```
make mrproper
```

Next use the following commands to extract the headers from the source. 
```
make headers
find usr/include -type f ! -name '*.h' -delete
cp -rv usr/include $LFS/usr
```

### Glibc-2.36

glibc-2.36 was unzipped
```
tar -xf glibc-2.36.tar.xz 
cd glibc-2.36
```
A symbolic link for LSB compliance was created. 
```
case $(uname -m) in
    i?86)   ln -sfv ld-linux.so.2 $LFS/lib/ld-lsb.so.3
    ;;
    x86_64) ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64
            ln -sfv ../lib/ld-linux-x86-64.so.2 $LFS/lib64/ld-lsb-x86-64.so.3
    ;;
esac
```


Some Glibc programs use non compliant directory to store runtime data. To fix this run the following command 
```
patch -Np1 -i ../glibc-2.36-fhs-1.patch
```

![image](https://user-images.githubusercontent.com/61421800/198849017-0b06c98b-e63d-4444-8e43-232e2a2c2600.png)

A build directory for glibc was created and the ldconfig and sln utilities were set to be installed into `/usr/sbin`
```
mkdir -v build
cd build
echo "rootsbindir=/usr/sbin" > configparms
```
![image](https://user-images.githubusercontent.com/61421800/198849120-79e09bbc-23e7-4545-bd8b-943f5b27c5b9.png)

Glibc was prepared for compilation
```
../configure                             \
      --prefix=/usr                      \
      --host=$LFS_TGT                    \
      --build=$(../scripts/config.guess) \
      --enable-kernel=3.2                \
      --with-headers=$LFS/usr/include    \
      libc_cv_slibdir=/usr/lib
```

The package was compiled and installed
```
make
make DESTDIR=$LFS install
```

The hardcoded path to the executable loader in the ldd script was fixed
```
sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd
```

A sanity check was run to make sure the basic functions of compiling and linking were done 

```
echo 'int main(){}' | gcc -xc -
readelf -l a.out | grep ld-linux
```

![image](https://user-images.githubusercontent.com/61421800/198850073-d5def71a-8479-4d45-86ff-ae578c810a3e.png)

The test file was then deleted after 
```
rm -v a.out
```

The installation of the limits.h was finalized with the following command
```
$LFS/tools/libexec/gcc/$LFS_TGT/12.2.0/install-tools/mkheaders
```
###  Libstdc++ from GCC-12.2.0

libstdc++ is apart of the gcc library, and so another build directory for Libstdc++ was created within the gcc directory 
```
cd gcc-12.2.0
mkdir lib-build
cd lib-build 
```
libbstdc++ was compiled and installed 

```
../libstdc++-v3/configure           \
    --host=$LFS_TGT                 \
    --build=$(../config.guess)      \
    --prefix=/usr                   \
    --disable-multilib              \
    --disable-nls                   \
    --disable-libstdcxx-pch         \
    --with-gxx-include-dir=/tools/$LFS_TGT/include/c++/12.2.0
make
make DESTDIR=$LFS install
```
The libtool archived files were deleted
```
rm -v $LFS/usr/lib/lib{stdc++,stdc++fs,supc++}.la
``` 
![image](https://user-images.githubusercontent.com/61421800/198850725-b5492509-76e3-464e-b4e1-b0fb4001ad4f.png)


## Milestone 2 check

A new script called `milestone2.cpp` was created located in `$LFS/sources/gblic-2.36`
```
#include <iostream>
using namespace std;

int main()
{
   cout << "testing milestone 2 functionality" << endl;
   return 0;
}

```

![image](https://user-images.githubusercontent.com/61421800/200189598-9e50790c-3e8a-47cc-9f0b-bc0ffa3708e6.png)


g++ was used to compile the script, the script was run, and readelf was run to verify that the binary was linked correctly.
```
g++ milestone 2.cpp -o milestone2
./milestone2
readelf -l milestone2 | grep ld-linux
rm milestone2.cpp
rm milestone2
``` 

![image](https://user-images.githubusercontent.com/61421800/200189649-4be65efd-d215-45e1-b187-42a6656b0288.png)
