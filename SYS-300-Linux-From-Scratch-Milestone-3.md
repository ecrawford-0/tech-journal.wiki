## Introduction 

The following covers chapter 6 and 7 of [LFS](https://www.linuxfromscratch.org/lfs/view/stable/index.html). 

- [Chapter 6 Cross Compiling Temporary Tools](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#chapter-6-cross-compiling-temporary-tools)
  - [M4-1.4.19](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#m4-1419) 
  - [Ncurses-6.3](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#ncurses-63)
  - [Bash-5.1.16](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#bash-5116)
  - [Coreutils-9.1](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#coreutils-91)
  - [Diffutils-3.8](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#diffutils-38)
  - [File-5.42](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#file-542)
  - [Findutils-4.9.0](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#findutils-490)
  - [Gawk-5.1.1](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#gawk-511)
  - [Grep-3.7](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#grep-37)
  - [Gzip-1.12](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#gzip-112)
  - [Make-4.3](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#make-43)
  - [Patch-2.7.6](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#patch-276)
  - [Sed-4.8](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#sed-48)
  - [Tar-1.34](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#tar-134)
  - [Xz-5.2.6](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#xz-526)
  - [Binutils-2.39 - Pass 2](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#binutils-239---pass-2)
  - [GCC-12.2.0 - Pass 2](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#gcc-1220---pass-2)
- [Chapter 7 Entering Chroot and Building Additional Temporary Tools](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3#chapter-7-entering-chroot-and-building-additional-temporary-tools)
   - [Changing ownership](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#changing-ownership)
   - [Preparing Virtual Kernel File Systems](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#changing-ownership)
   - [Entering the Chroot Environment](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#entering-the-chroot-environment)
  - [Required Directories](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#creating-directories)
  - [Creating Essential Files and Symlinks](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#creating-essential-files-and-symlinks)
  - [Gettext-0.21](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#gettext-021)
  - [Bison-3.8.2](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#bison-382) 
  - [Perl-5.36.0](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#perl-5360)
  - [Python-3.10.7](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#python-3107)
  - [Texinfo](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#texinfo)
  - [Util-linux](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#util-linux)
  - [Clean up and save the temporary system](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#clean-up-and-save-the-temporary-system)
     - [Creating a Backup](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#creating-a-backup)
     - [Restoring](https://github.com/ecrawford-0/tech-journal/wiki/SYS-300-Linux-From-Scratch-Milestone-3/#restoring)

## Chapter 6 Cross Compiling Temporary Tools 

### M4-1.4.19

Unzip the M4 tar file 
```
tar -xf m4-1.4.19.tar.xz 
cd m4-1.4.19
```
![image](https://user-images.githubusercontent.com/61421800/201538866-19768e18-6bbb-4b4c-9554-0aa93b700739.png)

Then compile and install the package 
```
time { ./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess),&& make && make DESTDIR=$LFS install;}
```
This took 2m3.889s 

![image](https://user-images.githubusercontent.com/61421800/201538995-4d508102-1e46-42f1-9bd2-e2946e848c04.png)


### Ncurses-6.3

Fire make sure gawk is found first during the configuration

```
sed -i s/mawk// configure
```

Next extract the tar file 
```
tar -xf ncurses-6.3.tar.gz 
cd ncurses-6.3
```

![image](https://user-images.githubusercontent.com/61421800/201539207-04e8db4d-1631-44b2-ade7-ae2ad2742ea8.png)


Next make the `tic` program on the build host with the following commands
```
mkdir build
pushd build
  ../configure
  make -C include
  make -C progs tic
popd
```

![image](https://user-images.githubusercontent.com/61421800/201539349-01758aea-7570-437c-8cf8-858a67a2db0d.png)


Then prepare ncurses for compilation 
```
./configure --prefix=/usr                \
            --host=$LFS_TGT              \
            --build=$(./config.guess)    \
            --mandir=/usr/share/man      \
            --with-manpage-format=normal \
            --with-shared                \
            --without-normal             \
            --with-cxx-shared            \
            --without-debug              \
            --without-ada                \
            --disable-stripping          \
            --enable-widec
```
![image](https://user-images.githubusercontent.com/61421800/201539496-00dd6658-8985-4750-b025-589e8664fce2.png)

Next compile and install the package 

```
make;
make DESTDIR=$LFS TIC_PATH=$(pwd)/build/progs/tic install
echo "INPUT(-lncursesw)" > $LFS/usr/lib/libncurses.so
```
![image](https://user-images.githubusercontent.com/61421800/201539637-a91d8e15-b4e1-40bd-ba8f-b147bb3d93ba.png)

### Bash-5.1.16

unzip the bash tar
```
tar -xf bash-5.1.16.tar.gz 
cd bash-5.1.16
```

![image](https://user-images.githubusercontent.com/61421800/201539677-d857969d-82c9-43cf-9ce2-e25e750776e9.png)

prepare bash for compilation
```
./configure --prefix=/usr                   \
            --build=$(support/config.guess) \
            --host=$LFS_TGT                 \
            --without-bash-malloc
```
![image](https://user-images.githubusercontent.com/61421800/201539790-019c0d6d-e8f8-44c7-8d4c-460b92e09c32.png)


compile and install the package
```
make
make DESTDIR=$LFS install
```
Then make a link for programs that use sh for the shell

```
ln -sv bash $LFS/bin/sh
```

![image](https://user-images.githubusercontent.com/61421800/201539967-c39c6b9a-af6c-441f-b8eb-c9268ea4ae2d.png)

### Coreutils-9.1

extract the coreutils tar
```
tar -xf coreutils-9.1.tar.xz 
cd coreutils-9.1
```

![image](https://user-images.githubusercontent.com/61421800/201540135-73678d5b-6b02-4a38-9aad-5eef6c16eb86.png)

Then prepare the package for compilation
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess) \
            --enable-install-program=hostname \
            --enable-no-install-program=kill,uptime
```
![image](https://user-images.githubusercontent.com/61421800/201540299-2f23e47e-d70f-48b1-bf38-236ff3e8bd34.png)


Then compile and install the package 

```
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201540472-d8a98c0f-7fac-4d23-8e55-973e6f059568.png)


Then move all the programs to their final locations 

```
mv -v $LFS/usr/bin/chroot              $LFS/usr/sbin
mkdir -pv $LFS/usr/share/man/man8
mv -v $LFS/usr/share/man/man1/chroot.1 $LFS/usr/share/man/man8/chroot.8
sed -i 's/"1"/"8"/'                    $LFS/usr/share/man/man8/chroot.8
```

![image](https://user-images.githubusercontent.com/61421800/201540479-09387c9f-7e1d-43ef-9eac-e3d9d917c8bd.png)



### Diffutils-3.8

unzip the diffutils tar
```
tar -xf diffutils-3.8.tar.xz 
cd diffutils-3.8
```
![image](https://user-images.githubusercontent.com/61421800/201540506-ac76ffd1-a84c-4360-a627-4c86bd8012ff.png)

Then prepare diffutils for compilation, compile the package, and finally install the package
```
./configure --prefix=/usr --host=$LFS_TGT
make 
make DESTDIR=$LFS install
```
![image](https://user-images.githubusercontent.com/61421800/201540616-0af47ff6-e9a4-4196-9337-a5c361b649b6.png)

### File-5.42
unzip the file tar
```
tar -xf file-5.42.tar.gz
cd file-5.42
```
![image](https://user-images.githubusercontent.com/61421800/201540650-24f4459c-8cac-49d2-abd8-5eb5bd9280cb.png)


Make a build directory and build the file command so its the same version as the one we are building
```
mkdir build
pushd build
  ../configure --disable-bzlib      \
               --disable-libseccomp \
               --disable-xzlib      \
               --disable-zlib
  make
popd
```
![image](https://user-images.githubusercontent.com/61421800/201540745-b4380209-7e7d-4f15-b634-60c4f03f0714.png)


Then prepare file for compilation, compile the package, and install the package
```
./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess)
make FILE_COMPILE=$(pwd)/build/src/file
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201540898-c8900e75-c384-4973-bc5a-1f86b16b2817.png)

Then remove the libtool archive file since it can be harmful for cross compilation
```
rm -v $LFS/usr/lib/libmagic.la
```
![image](https://user-images.githubusercontent.com/61421800/201540917-e5d4419d-5245-4f1d-a42c-dec92e78d14a.png)


### Findutils-4.9.0

extract the findutils tar file
```
tar -xf findutils-4.9.0.tar.xz 
cd findutils-4.9.0
```

![image](https://user-images.githubusercontent.com/61421800/201540962-efdeabfe-6f89-4a00-baa7-3576bdad55de.png)

Prepare the package for compilation, compile the package, and install the package 
```
./configure --prefix=/usr                   \
            --localstatedir=/var/lib/locate \
            --host=$LFS_TGT                 \
            --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201541138-0e1e8445-e3b0-4034-87d1-69f66cb22c97.png)

### Gawk-5.1.1

Unzip the tar file for gawk
```
tar -xf gawk-5.1.1.tar.xz
cd gawk-5.1.1
```

![image](https://user-images.githubusercontent.com/61421800/201541157-9224e9e7-2333-4ef4-94d5-785ad5cc5522.png)

Make sure unneeded files are not installed
```
sed -i 's/extras//' Makefile.in
```

Prepare Gawk for installation, compile the package, install the package

```
./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```
![image](https://user-images.githubusercontent.com/61421800/201541264-6c35a983-9ff6-4c2a-b316-aabb98a0f6a8.png)

### Grep-3.7

extract the grep tar file
```
tar -xf grep-3.7.tar.xz 
cd grep-3.7
```

![image](https://user-images.githubusercontent.com/61421800/201541302-a7e3176a-5d0e-4d50-9fb5-e802608a1301.png)

Prepare grep for compilation, compile the package, install the package
```
./configure --prefix=/usr   \
            --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201541441-6e21f30c-3e4a-4cc3-9623-73e4fd5a8bdd.png)

### Gzip-1.12

extract the gzip tar file
```
tar -xf gzip-1.12.tar.xz
cd gzip-1.12
```
![image](https://user-images.githubusercontent.com/61421800/201541473-0264b531-1d41-46d5-9b49-478789a67dea.png)


Prepare gzip for compilation, compile the package, and install the package
```
./configure --prefix=/usr --host=$LFS_TGT
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201541557-ec231967-2d32-4ae6-b8ab-8fffcda8a5f2.png)

### Make-4.3

extract the make tar file
```
tar -xf make-4.3.tar.gz
cd make-4.3
```
![image](https://user-images.githubusercontent.com/61421800/201541571-1403b54d-654e-4042-8d0b-c68d7b26634c.png)


Prepare make for compilation, compile the package, install the package

```
./configure --prefix=/usr   \
            --without-guile \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install

![image](https://user-images.githubusercontent.com/61421800/201541814-6543ad8b-dc77-4b0f-9e6b-7933ccf81176.png)

```
### Patch-2.7.6

extract the patch tar file
```
tar -xf patch-2.7.6.tar.xz
cd patch-2.7.6
```
![image](https://user-images.githubusercontent.com/61421800/201541864-bda6fa5b-c166-424e-b77e-5974b024a755.png)


Prepare the patch file for compilation, compile the package, and install the package
```
./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201541984-b8f5f6a6-a479-436e-bb6f-b859fac6d287.png)

### Sed-4.8

extract the sed tar file 

```
tar -xf sed-4.8.tar.xz 
cd sed-4.8
```
![image](https://user-images.githubusercontent.com/61421800/201542017-89125580-aeed-4b60-a0a5-d6e56bcc5a60.png)

Prepare sed for compilation, compile the package, and install the package 
```
./configure --prefix=/usr   \
            --host=$LFS_TGT
make 
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201542140-13ae7a63-5f94-46c0-b3fb-1d5dc337946c.png)

### Tar-1.34

Extract the Tar file
```
tar -xf tar-1.34.tar.xz 
cd  tar-1.34.tar
```
![image](https://user-images.githubusercontent.com/61421800/201542156-10a8b2a4-c883-4fca-8f76-ffeb0c2257ef.png)

Then prepare tar for compilation, compile the package, and install the package
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess)
make
make DESTDIR=$LFS install
```
![image](https://user-images.githubusercontent.com/61421800/201542297-9eb2b46f-b14f-4f75-8585-3f2c7c264193.png)

### Xz-5.2.6

extract the Xz tar file

```
tar -xf xz-5.2.6.tar.xz 
cd xz-5.2.6
```
![image](https://user-images.githubusercontent.com/61421800/201542320-d7065d6e-945e-4f91-a895-5f4d7b82ec67.png)


Prepare Xz for compilation, compile the package, install the package.
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess) \
            --disable-static                  \
            --docdir=/usr/share/doc/xz-5.2.6
make
make DESTDIR=$LFS install
```

![image](https://user-images.githubusercontent.com/61421800/201542446-f0de77fc-1443-4101-915f-d59393f733a3.png)

Then remove the libtool archive file since it is harmful for cross compilation 
```
rm -v $LFS/usr/lib/liblzma.la
```
![image](https://user-images.githubusercontent.com/61421800/201542479-ff4dc676-10db-46e0-96de-1b8f7e903a44.png)

### Binutils-2.39 - Pass 2
The binutils should have already been extracted during pass 1 move to the directory 

```
cd binutils-2.39
```

The binutils has an outdated version of libtool copy in the tarball, to fix this run the following command 
```
sed '6009s/$add_dir//' -i ltmain.sh
```

Next go to the build directory and delete everything in it 
```
cd build
rm -rf *
```
![image](https://user-images.githubusercontent.com/61421800/201542773-d090188b-822a-4663-be40-948f218b5122.png)

Then prepare binutils for compilation again with new options 
```
../configure                   \
    --prefix=/usr              \
    --build=$(../config.guess) \
    --host=$LFS_TGT            \
    --disable-nls              \
    --enable-shared            \
    --enable-gprofng=no        \
    --disable-werror           \
    --enable-64-bit-bfd
```

![image](https://user-images.githubusercontent.com/61421800/201542849-e3830f82-656a-4be3-a76e-cec88adfcd07.png)

Compile and install the package 
```
make
make DESTDIR=$LFS install
```
![image](https://user-images.githubusercontent.com/61421800/201543361-61a730ac-e302-47ac-a65a-389f7ff11b0e.png)


Remove the libtool archive file
```
rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes}.{a,la}
```

![image](https://user-images.githubusercontent.com/61421800/201543384-b4cfd3da-c622-47af-9454-4e9ac217852d.png)

### GCC-12.2.0 - Pass 2

All the necessary packages should have extracted installed during pass 1. Move to the gcc build directory and delete everything.
```
cd gcc-12.2.0/build/
rm -rf *
```
 
![image](https://user-images.githubusercontent.com/61421800/201543520-d521dde8-5c4b-4caf-bf53-2e7c5fb126c8.png)

change the default directory name for 64-bit libraries to lib
```
cd ..
case $(uname -m) in
  x86_64)
    sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64
  ;;
esac
```
![image](https://user-images.githubusercontent.com/61421800/201543591-f22c5fc7-b065-4955-8337-2c424a6d9f3c.png)

Override the building rule of the libgg and libstdc++ headers
```
sed '/thread_header =/s/@.*@/gthr-posix.h/' \
    -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in
```

Move back to the GCC build directory
```
cd build
```
Then prepare GCC for compilation, compile the package, install the package
```
../configure                                       \
    --build=$(../config.guess)                     \
    --host=$LFS_TGT                                \
    --target=$LFS_TGT                              \
    LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc      \
    --prefix=/usr                                  \
    --with-build-sysroot=$LFS                      \
    --enable-initfini-array                        \
    --disable-nls                                  \
    --disable-multilib                             \
    --disable-decimal-float                        \
    --disable-libatomic                            \
    --disable-libgomp                              \
    --disable-libquadmath                          \
    --disable-libssp                               \
    --disable-libvtv                               \
    --enable-languages=c,c++
make
make DESTDIR=$LFS install
```
![image](https://user-images.githubusercontent.com/61421800/201546653-62e24fbc-6796-4652-bf4e-d3b8eb29cc28.png)

Then create a utility symlink
```
ln -sv gcc $LFS/usr/bin/cc
```
![image](https://user-images.githubusercontent.com/61421800/201546667-a49374d4-1e34-490b-9987-02d249315e76.png)

## Chapter 7 Entering Chroot and Building Additional Temporary Tools
_*Note the following commands are run as the root user, not the LFS user_

### Changing ownership 
Currently the whole directory hierarchy in $LFS is owned by the LFS user, this needs to be changed since the LFS user only exists on the host system and this will mean all the directories and files will be owned by a user ID with a corresponding account. To fix this run the following command:

```
chown -R root:root $LFS/{usr,lib,var,etc,bin,sbin,tools}
case $(uname -m) in
  x86_64) chown -R root:root $LFS/lib64 ;;
esac
``` 
![image](https://user-images.githubusercontent.com/61421800/201553997-4f66a065-8632-4c67-b5e5-85d99bd010df.png)

### Preparing Virtual Kernel File Systems

Next the /dev, /proc /sys, and /run directories are created 

```
mkdir -pv $LFS/{dev,proc,sys,run}
```

![image](https://user-images.githubusercontent.com/61421800/201554225-5380eb0a-cb93-42f7-9533-7382e8ac284f.png)


A bind mount is done to create a mirro directory to another location. 
```
mount -v --bind /dev $LFS/dev
```
![image](https://user-images.githubusercontent.com/61421800/201554296-57932f40-7297-4df3-a92f-75c6e7c58b21.png)

The remaining virtual kernel systems are mounted 
```
mount -v --bind /dev/pts $LFS/dev/pts
mount -vt proc proc $LFS/proc
mount -vt sysfs sysfs $LFS/sys
mount -vt tmpfs tmpfs $LFS/run
```

![image](https://user-images.githubusercontent.com/61421800/201554429-074fd891-8a9c-443a-8fb0-da08b15edee9.png)

For some systems /dev/shm is a symbolic link to /run/shm, if this is the case then a directory needs to be created 


```
if [ -h $LFS/dev/shm ]; then
  mkdir -pv $LFS/$(readlink $LFS/dev/shm)
fi
```
![image](https://user-images.githubusercontent.com/61421800/201554506-fc23d7e3-6b47-4a01-96e8-6aeb5214fb24.png)

### Entering the Chroot Environment
Since all packages required to build the rest of the tools are on the systems it's time to enter the chroot environment which is used for installing the final system. _Again note that the root user is used to run the commands_
 
```
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login
```
The bash prompt will say `(lfs chroot) I have no name!` this is normal because the /etc/passwd file doesn't exist yet

![image](https://user-images.githubusercontent.com/61421800/201554856-4be407fd-92b6-46b7-b86a-a8dc7b53c8c4.png)

### Creating Directories

The full LFS file structure is created now. The root-level directories are created first with the following 
```
mkdir -pv /{boot,home,mnt,opt,srv}
```

![image](https://user-images.githubusercontent.com/61421800/201554937-c667ed4e-f71d-4dc1-8853-3f518b71b5b1.png)

Required subdirectories below root-level are created after

```
mkdir -pv /etc/{opt,sysconfig}
mkdir -pv /lib/firmware
mkdir -pv /media/{floppy,cdrom}
mkdir -pv /usr/{,local/}{include,src}
mkdir -pv /usr/local/{bin,lib,sbin}
mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}
mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}
mkdir -pv /usr/{,local/}share/man/man{1..8}
mkdir -pv /var/{cache,local,log,mail,opt,spool}
mkdir -pv /var/lib/{color,misc,locate}

ln -sfv /run /var/run
ln -sfv /run/lock /var/lock

install -dv -m 0750 /root
install -dv -m 1777 /tmp /var/tmp
```

![image](https://user-images.githubusercontent.com/61421800/201555020-dc4cace9-cb5b-474b-b99c-ce16a7f94e56.png)
![image](https://user-images.githubusercontent.com/61421800/201555038-eeceb573-ddf2-4c35-afb1-e24271e341c3.png)

### Creating Essential Files and Symlinks 

The symbolic link for `/etc/mtab` is created 
```
ln -sv /proc/self/mounts /etc/mtab
```
![image](https://user-images.githubusercontent.com/61421800/201555114-9842538b-b3bb-475b-8133-2049c16110b5.png)

A basic `/etc/hosts` file is created 
```
cat > /etc/hosts << EOF
127.0.0.1  localhost $(hostname)
::1        localhost
EOF
```

![image](https://user-images.githubusercontent.com/61421800/201555150-edbe4d0c-7ef9-42d6-bca1-e40caa03ed66.png)

The `/etc/passwd` file is created

```
cat > /etc/passwd << "EOF"
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/dev/null:/usr/bin/false
daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false
messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false
uuidd:x:80:80:UUID Generation Daemon User:/dev/null:/usr/bin/false
nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false
EOF
```
![image](https://user-images.githubusercontent.com/61421800/201555227-8b2d45e8-bbfc-42fb-a092-48c82b77daf8.png)

The `/etc/group` file is created
```
cat > /etc/group << "EOF"
root:x:0:
bin:x:1:daemon
sys:x:2:
kmem:x:3:
tape:x:4:
tty:x:5:
daemon:x:6:
floppy:x:7:
disk:x:8:
lp:x:9:
dialout:x:10:
audio:x:11:
video:x:12:
utmp:x:13:
usb:x:14:
cdrom:x:15:
adm:x:16:
messagebus:x:18:
input:x:24:
mail:x:34:
kvm:x:61:
uuidd:x:80:
wheel:x:97:
users:x:999:
nogroup:x:65534:
EOF
```
![image](https://user-images.githubusercontent.com/61421800/201555311-0b93229d-042e-4a34-bb12-8ff21934e564.png)

Some tests in chapter 8 require a regular user. This user is created here and deleted at the end of chapter 8.
```
echo "tester:x:101:101::/home/tester:/bin/bash" >> /etc/passwd
echo "tester:x:101:" >> /etc/group
install -o tester -d /home/tester
```

![image](https://user-images.githubusercontent.com/61421800/201555427-a124c7ac-5328-4bb9-aabf-0a505301a3f6.png)

To remove the I have no name! prompt start a new shell. Since `/etc/passwd` and `/etc/group` have been created, it should get rid of the message 

```
exec /usr/bin/bash --login
```
![image](https://user-images.githubusercontent.com/61421800/201555514-2b63a5e1-c5f2-45f8-9248-f4e4b8ff5444.png)

The `login`, `agetty`, and `init` programs need initialized and given proper permissions 
```
touch /var/log/{btmp,lastlog,faillog,wtmp}
chgrp -v utmp /var/log/lastlog
chmod -v 664  /var/log/lastlog
chmod -v 600  /var/log/btmp
```
![image](https://user-images.githubusercontent.com/61421800/201555627-9df78041-856c-48d0-972d-64e8425faa0e.png)

### Gettext-0.21

Move to `/sources` and extract the Gettext package
```
cd /sources
tar -xf gettext-0.21.tar.xz
cd gettext-0.21
```
![image](https://user-images.githubusercontent.com/61421800/201556495-56b26892-dfa9-4d2c-8df1-7b14d4dcebb1.png)

Prepare Gettext for compilation, compile the package, and install 
`msgfmt`, `msgmerge`, and `xgettext` programs
```
./configure --disable-shared
make
cp -v gettext-tools/src/{msgfmt,msgmerge,xgettext} /usr/bin 
```
![image](https://user-images.githubusercontent.com/61421800/201557749-3ef66f63-d37e-47b7-82cc-0f9acce0c2d5.png)


### Bison-3.8.2

extract the bison package
```
cd .. 
tar -xf bison-3.8.2.tar.xz 
cd bison-3.8.2
```
![image](https://user-images.githubusercontent.com/61421800/201557999-e9948444-a95a-465d-abf2-0c675aaff3b2.png)

Prepare Bison for compilation, compile the package and install the package
```
./configure --prefix=/usr \
            --docdir=/usr/share/doc/bison-3.8.2
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/201558349-a0113f8f-fd5f-4b7e-af38-de6b8f7597c4.png)

### Perl-5.36.0
```
cd ..
tar -xf perl-5.36.0.tar.xz 
cd perl-5.36.0
```
![image](https://user-images.githubusercontent.com/61421800/201558432-94358460-84f7-4e57-8f99-2f7d4b7b4276.png)

Prepare Perl for compilation, compile the package, and install the package

```
sh Configure -des                                        \
             -Dprefix=/usr                               \
             -Dvendorprefix=/usr                         \
             -Dprivlib=/usr/lib/perl5/5.36/core_perl     \
             -Darchlib=/usr/lib/perl5/5.36/core_perl     \
             -Dsitelib=/usr/lib/perl5/5.36/site_perl     \
             -Dsitearch=/usr/lib/perl5/5.36/site_perl    \
             -Dvendorlib=/usr/lib/perl5/5.36/vendor_perl \
             -Dvendorarch=/usr/lib/perl5/5.36/vendor_perl
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/201559419-3d9225b7-5881-4e2f-87cd-e0782e444419.png)


### Python-3.10.7

```
cd ..
tar -xf Python-3.10.7.tar.xz
cd Python-3.10.7
```

![image](https://user-images.githubusercontent.com/61421800/201559574-a6661ace-b50b-47b6-8f61-7ad2b1b93bb5.png)

Prepare Python for compilation, compile the package, and install the package
```
./configure --prefix=/usr   \
            --enable-shared \
            --without-ensurepip
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/201560470-0feaf474-779d-455d-a75e-6ba4d6af7e39.png)

### Texinfo
extract the texinfo package
```
cd ..
tar -xf texinfo-6.8.tar.xz
cd texinfo-6.8
```
![image](https://user-images.githubusercontent.com/61421800/201560535-09927ac8-c056-47da-8b35-032bc1e23cb4.png)

Prepare Texinfo for compilation, compile the package, and install the package
```
./configure --prefix=/usr
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/201560849-a0219165-d345-4870-ac22-1da4aaaa0126.png)

### Util-linux

Use the `/var/lib/hwclock` directory instead of the regular `/etc/` directory, create his new directory 
```
mkdir -pv /var/lib/hwclock
```
![image](https://user-images.githubusercontent.com/61421800/201560909-65f11e91-c013-430f-a9b1-283e3b5c942f.png)

Extract the Util-linux package
```
cd .. 
tar -xf util-linux-2.38.1.tar.xz
cd util-linux-2.38.1
```

![image](https://user-images.githubusercontent.com/61421800/201560954-d4108d79-5e0d-4aa3-996d-6264ecb0f158.png)

Prepare Util-linux for compilation, compile the package, and install the package
```
./configure ADJTIME_PATH=/var/lib/hwclock/adjtime    \
            --libdir=/usr/lib    \
            --docdir=/usr/share/doc/util-linux-2.38.1 \
            --disable-chfn-chsh  \
            --disable-login      \
            --disable-nologin    \
            --disable-su         \
            --disable-setpriv    \
            --disable-runuser    \
            --disable-pylibmount \
            --disable-static     \
            --without-python     \
            runstatedir=/run
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/201561679-ad6158a0-004e-4f94-894d-e8df8925084a.png)

### Clean up and save the temporary system
Remove currently installed documentation to save about 35 MB.
```
rm -rf /usr/share/{info,man,doc}/*
```

Remove the liltool .la files
```
find /usr/{lib,libexec} -name \*.la -delete
```

Finally remove the /tools directory as it is no longer needed
```
rm -rf /tools
```

![image](https://user-images.githubusercontent.com/61421800/201562107-ae6e9e6b-167e-4199-98bc-57899cf5ef1b.png)

#### Creating a Backup
Next a backup will be created for later reuse. This is all optional but is a good idea to backup to current system in the event something goes wrong later down the line. If snapshots are being used then its not super necessary to do this backup step since it takes a long time. _In my case I relied on snapshots so I did not create a backup this way._


First exit out the chroot environment 

```
exit
```

Then unmount the virtual file systems
```
umount $LFS/dev/pts
umount $LFS/{sys,proc,run,dev}
```

Create the backup with the following command, this will take a relatively long time 
```
cd $LFS
tar -cJpf $HOME/lfs-temp-tools-11.2.tar.xz .
```
#### Restoring 
**MAKE SURE TO CHANGE TO THE $LFS DIRECTORY OR THIS COMMAND WILL DESTROY THE ENTIRE HOST SYSTEM**

```
cd $LFS
rm -rf ./*
tar -xpf $HOME/lfs-temp-tools-11.2.tar.xz
```
