## Introduction

The following will document finishing building linux from scratch.

## Chapter 8 

For the following make sure to be in the chroot environment

### Man pages
extract the man-pages tar file
```
tar -xf man-pages-5.13.tar.xz
cd man-pages-5.13
```
![image](https://user-images.githubusercontent.com/61421800/203190903-e785760f-1de6-4d77-b976-b0970ff45dd7.png)

Install the man-pages with the following command
```
make prefix=/usr install
```

![image](https://user-images.githubusercontent.com/61421800/203191447-629a9e24-549a-4239-a0cb-00b6c0feb609.png)



## Iana-Etc-2022812

extract the iana package then copy over the files into place
```
tar -xf iana-etc-20220812.tar.gz 
cd iana-etc-20220812
cp services protocols /etc
```

![image](https://user-images.githubusercontent.com/61421800/203191816-0dc149b9-18f5-4d23-890f-4e055b10b3a6.png)

## Glibc-2.36

Move over to the glibc directory and apply the patch with the following command

```
cd glibc-2.36/
patch -Np1 -i ../glibc-2.36-fhs-1.patch
```

![image](https://user-images.githubusercontent.com/61421800/203193990-8f9c7278-3578-4958-81f9-63709dad3507.png)

Next move over to the build directory, and delete everything inside 
```
cd build
rm -rf *
```

![image](https://user-images.githubusercontent.com/61421800/203196496-803e012d-b2d1-40a3-b7c9-324588bf65d6.png)

Ensure that the ldconfig and sln utilities will be installed into `/usr/sbin`

```
echo "rootsbindir=/usr/sbin" > configparms
``` 
![image](https://user-images.githubusercontent.com/61421800/203196718-bc92b51d-842b-4e1c-9cb3-fe0ff3d9ae81.png)

next prepare glibc for compilation and compile the package
```
../configure --prefix=/usr                            \
             --disable-werror                         \
             --enable-kernel=3.2                      \
             --enable-stack-protector=strong          \
             --with-headers=/usr/include              \
             libc_cv_slibdir=/usr/lib
```
![image](https://user-images.githubusercontent.com/61421800/203197290-40ef3f23-760e-40aa-a6c0-c9caeedcf714.png)

Then compile the package
_This will take 24 SBUs so it will take a while to check how long this process took use the time command preceding make_
```
time make
```

![image](https://user-images.githubusercontent.com/61421800/203203722-df8d7bb2-47ed-483b-9cdd-02544e8fba5b.png)


Next check run the following command to run 4200 tests.

```
make check
```
Generally a few tests will fail, to check which ones failed use the following command. The following are some failures which are not harmful. 

- io/tst-lchmod is known to fail in the LFS chroot environment.

- misc/tst-ttyname is known to fail in the LFS chroot environment.

- The nss/tst-nss-files-hosts-long test is known to fail if the system has no non-loopback IP addresses.

- The stdlib/tst-arc4random-thread test is known to fail if the host kernel is relatively old.

- Some tests, for example nss/tst-nss-files-hosts-multi, are known to fail on relatively slow systems due to an internal timeout.

In my test 5019 tests passed, 18 failed, 124 tests were unsupported, 16 unexpectedly failed and 4 unexpectedly passed. [Here](https://github.com/ecrawford-0/tech-journal/blob/master/LFS/milestone-3/make-check-results) is a link to the results from the tests that did not pass.

![image](https://user-images.githubusercontent.com/61421800/203223227-e866bedc-9509-4024-b032-d11b799220ac.png)

Several of the failures were errors found on the list, so it is safe to continue. 

Next create the `/etc/ld.so/conf` file, which will prevent a warning message
```
touch /etc/ld.so.conf
```

![image](https://user-images.githubusercontent.com/61421800/204405360-5d568839-7762-497a-9f3a-12b3a5b9f026.png)

Fix the makefile to skip an unneeded sanity check 
```
sed '/test-installation/s@$(PERL)@echo not running@' -i ../Makefile
```

![image](https://user-images.githubusercontent.com/61421800/204405491-2a1ea621-27a2-4b08-b59e-7523f2b22d6e.png)

install the package
```
make install
```

![image](https://user-images.githubusercontent.com/61421800/204405907-7256ea39-415b-4df4-bbf9-da4452d99ee0.png)


Fix the hardcoded path to the executable loader 
```
sed '/RTLDLIST=/s@/usr@@g' -i /usr/bin/ldd
```
![image](https://user-images.githubusercontent.com/61421800/204405960-da3293ac-fee9-4372-8b81-2204bd5ae61b.png)

Next install the configuration file, create the runtime directory for nscd, and install the support files 
```
cp -v ../nscd/nscd.conf /etc/nscd.conf
mkdir -pv /var/cache/nscd

install -v -Dm644 ../nscd/nscd.tmpfiles /usr/lib/tmpfiles.d/nscd.conf
install -v -Dm644 ../nscd/nscd.service /usr/lib/systemd/system/nscd.service
```
![image](https://user-images.githubusercontent.com/61421800/204406431-75df4b08-1686-49a4-ab25-412e1d2f8e97.png)

Next install the locals. If some are missing, the test suites from future packages could be skipped. Run the following command to install the locals which are necessary for optimal coverage of tests 
```
mkdir -pv /usr/lib/locale
localedef -i POSIX -f UTF-8 C.UTF-8 2> /dev/null || true
localedef -i cs_CZ -f UTF-8 cs_CZ.UTF-8
localedef -i de_DE -f ISO-8859-1 de_DE
localedef -i de_DE@euro -f ISO-8859-15 de_DE@euro
localedef -i de_DE -f UTF-8 de_DE.UTF-8
localedef -i el_GR -f ISO-8859-7 el_GR
localedef -i en_GB -f ISO-8859-1 en_GB
localedef -i en_GB -f UTF-8 en_GB.UTF-8
localedef -i en_HK -f ISO-8859-1 en_HK
localedef -i en_PH -f ISO-8859-1 en_PH
localedef -i en_US -f ISO-8859-1 en_US
localedef -i en_US -f UTF-8 en_US.UTF-8
localedef -i es_ES -f ISO-8859-15 es_ES@euro
localedef -i es_MX -f ISO-8859-1 es_MX
localedef -i fa_IR -f UTF-8 fa_IR
localedef -i fr_FR -f ISO-8859-1 fr_FR
localedef -i fr_FR@euro -f ISO-8859-15 fr_FR@euro
localedef -i fr_FR -f UTF-8 fr_FR.UTF-8
localedef -i is_IS -f ISO-8859-1 is_IS
localedef -i is_IS -f UTF-8 is_IS.UTF-8
localedef -i it_IT -f ISO-8859-1 it_IT
localedef -i it_IT -f ISO-8859-15 it_IT@euro
localedef -i it_IT -f UTF-8 it_IT.UTF-8
localedef -i ja_JP -f EUC-JP ja_JP
localedef -i ja_JP -f SHIFT_JIS ja_JP.SJIS 2> /dev/null || true
localedef -i ja_JP -f UTF-8 ja_JP.UTF-8
localedef -i nl_NL@euro -f ISO-8859-15 nl_NL@euro
localedef -i ru_RU -f KOI8-R ru_RU.KOI8-R
localedef -i ru_RU -f UTF-8 ru_RU.UTF-8
localedef -i se_NO -f UTF-8 se_NO.UTF-8
localedef -i ta_IN -f UTF-8 ta_IN.UTF-8
localedef -i tr_TR -f UTF-8 tr_TR.UTF-8
localedef -i zh_CN -f GB18030 zh_CN.GB18030
localedef -i zh_HK -f BIG5-HKSCS zh_HK.BIG5-HKSCS
localedef -i zh_TW -f UTF-8 zh_TW.UTF-8
```
![image](https://user-images.githubusercontent.com/61421800/204408080-ccc57cc7-3afb-4cad-a80c-6495bb4de862.png)

_make sure the local for your own country, language, and character are set if not already installed_

Next install other locals which are required for more tests 
```
localedef -i POSIX -f UTF-8 C.UTF-8 2> /dev/null || true
localedef -i ja_JP -f SHIFT_JIS ja_JP.SJIS 2> /dev/null || true
```

![image](https://user-images.githubusercontent.com/61421800/204408319-1627bc88-d8f9-4553-9c5a-57a7bdda745e.png)

Add the nsswitch.conf with the following command

```
cat > /etc/nsswitch.conf << "EOF"
# Begin /etc/nsswitch.conf

passwd: files
group: files
shadow: files

hosts: files dns
networks: files

protocols: files
services: files
ethers: files
rpc: files

# End /etc/nsswitch.conf
EOF
```

![image](https://user-images.githubusercontent.com/61421800/204408623-816c8f26-77d4-4174-b908-4d2ee451a72d.png)

Install and setup time zone data with the following command
```
tar -xf ../../tzdata2022c.tar.gz

ZONEINFO=/usr/share/zoneinfo
mkdir -pv $ZONEINFO/{posix,right}

for tz in etcetera southamerica northamerica europe africa antarctica  \
          asia australasia backward; do
    zic -L /dev/null   -d $ZONEINFO       ${tz}
    zic -L /dev/null   -d $ZONEINFO/posix ${tz}
    zic -L leapseconds -d $ZONEINFO/right ${tz}
done

cp -v zone.tab zone1970.tab iso3166.tab $ZONEINFO
zic -d $ZONEINFO -p America/New_York
unset ZONEINFO
```
![image](https://user-images.githubusercontent.com/61421800/204408980-6cce8ea7-7595-40fe-bf6d-8afa71246226.png)

Next use tzselect to determine the local time zone, it will show a menu, select the appropriate options when done it will tell what the timezone to use   
```
tzselect
```

![image](https://user-images.githubusercontent.com/61421800/204409466-f36ea2d3-fc10-41c5-a646-e29f45081e26.png)

Next create the `/etc/localtime` file command. Make sure to swap out the <xxx> with the TZ output from the previous command 

```
ln -sfv /usr/share/zoneinfo/<xxx> /etc/localtime
```

![image](https://user-images.githubusercontent.com/61421800/204410026-51b50866-f609-4b74-8ef4-e9d5a53e5568.png)


Configure the dynamic loader. Create a new file with the following command

```
cat > /etc/ld.so.conf << "EOF"
# Begin /etc/ld.so.conf
/usr/local/lib
/opt/lib

EOF
```

The dynamic loader can also search in a directory and include contents of files found there. To add this capability run the following commands
```
cat >> /etc/ld.so.conf << "EOF"
# Add an include directory
include /etc/ld.so.conf.d/*.conf

EOF
mkdir -pv /etc/ld.so.conf.d
```

![image](https://user-images.githubusercontent.com/61421800/204410410-e7bfa320-525a-4273-a4e9-c4c52a5cc41f.png)


### Zlib-1.2.12

extract the zlib package
```
tar -xf zlib-1.2.13.tar.xz 
```
![image](https://user-images.githubusercontent.com/61421800/204410713-3f4715c0-a44f-4740-a299-2e539c219e8d.png)

prepare and compile zlib
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/204410962-fa2e366c-adf4-47e0-aa69-bc0beca91ac3.png)


test the results 
```
make check
```

![image](https://user-images.githubusercontent.com/61421800/204410997-5760527d-9069-42fe-8bd8-27c25c091e16.png)

install the package, and remove a useless static library
```
make install
rm -fv /usr/lib/libz.a
```
![image](https://user-images.githubusercontent.com/61421800/204411081-8557bf90-7b24-4104-be46-f743c1aa9e80.png)

### Bzip2-1.0.8

extract the bzip package
```
tar -xf bzip2-1.0.8.tar.gz
cd bzip2-1.0.8
```

![image](https://user-images.githubusercontent.com/61421800/204411288-ea603bde-af96-4beb-aa05-fe2b8066d3bf.png)

Apply the patch that will install the documentation for the package
```
patch -Np1 -i ../bzip2-1.0.8-install_docs-1.patch
```

Run the following command to ensure installation of symbolic links are relative
```
sed -i 's@\(ln -s -f \)$(PREFIX)/bin/@\1@' Makefile
```
Make sure the man pages are installed in the correct location
```
sed -i "s@(PREFIX)/man@(PREFIX)/share/man@g" Makefile
```
![image](https://user-images.githubusercontent.com/61421800/204411578-a300c96b-5b78-4f3b-ac0e-1478e89661f9.png)

prepare bzip for compilation, and then compile the package 
```
make -f Makefile-libbz2_so
make clean
make
```
![image](https://user-images.githubusercontent.com/61421800/204412021-4c619f6e-8617-4b69-aa92-3b9849c8e156.png)
Install the programs
```
make PREFIX=/usr install
```
![image](https://user-images.githubusercontent.com/61421800/204412076-4febadae-3b18-4f68-b45b-2c6d0bd51665.png)

Install the shared library
```
cp -av libbz2.so.* /usr/lib
ln -sv libbz2.so.1.0.8 /usr/lib/libbz2.so
```

![image](https://user-images.githubusercontent.com/61421800/204412475-0b7a3c32-c653-4be2-a26a-2197d751269a.png)

Install the shared bzip binary into the /usr/bin directory and replace 2 copies with symlinks 

```
cp -v bzip2-shared /usr/bin/bzip2
for i in /usr/bin/{bzcat,bunzip2}; do
  ln -sfv bzip2 $i
done
```

Finally remove a useless static library
```
rm -fv /usr/lib/libbz2.a
``` 

![image](https://user-images.githubusercontent.com/61421800/204412680-bd8d97cf-81ff-4684-ae04-af1d2f78527e.png)

### Xz-5.2.6

extract the xz package
```
tar -xf xz-5.2.6.tar.xz 
cd xz-5.2.6.tar
```
![image](https://user-images.githubusercontent.com/61421800/204412945-5e5367b6-be5c-4328-8091-af46c6627505.png)

prepare the package for compilation, and compile the package
```
./configure --prefix=/usr    \
            --disable-static \
            --docdir=/usr/share/doc/xz-5.2.6
make
```
![image](https://user-images.githubusercontent.com/61421800/204413701-6d19d70d-c0ee-4b9a-93ee-4932dd570aa1.png)


Test results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204413969-447734f8-3108-4d42-b4f7-d835f618f374.png)

install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/204414095-3955a79d-d2f8-4700-80c3-a89518cc2b1d.png)

### Zstd-1.5.2

extract the zstd package, and apply the patch 
```
tar -xf zstd-1.5.2.gz
cd zstd-1.5.2

patch -Np1 -i ../zstd-1.5.2-upstream_fixes-1.patch
```
![image](https://user-images.githubusercontent.com/61421800/204414240-a9591c72-e8f6-487d-892c-bdee54588dd9.png)

compile the package, and test the results 
```
make prefix=/usr
make check 
```

![image](https://user-images.githubusercontent.com/61421800/204416349-1c16c0c1-cf25-4d6e-ba1c-8b1df6794c48.png)

Install the package and remove the static library if the file exists
```
make prefix=/usr install
rm -v /usr/lib/libzstd.a
```

![image](https://user-images.githubusercontent.com/61421800/204416783-8b5d90ab-aaff-40ac-acfd-e39ccaf69a57.png)


### File-5.42
extract the file package
```
tar file-5.42.tar.gz 
cd file-5.42
```
![image](https://user-images.githubusercontent.com/61421800/204416910-cafdaee0-d5fd-42a7-9505-301cf287f725.png)

prepare the package for compilation, compile the package, and test the results
```
./configure --prefix=/usr
make
make check
```

![image](https://user-images.githubusercontent.com/61421800/204417477-8ced7a77-e2b2-496e-b7ba-ad9bf490f8c8.png)

Install the package
```
make install 
```

![image](https://user-images.githubusercontent.com/61421800/204417574-142095c1-bd4b-46c6-9af6-4a2a15b7a8ee.png)

### Readline-8.1.2

Extract the readline package. Re-installing readline will cause old libraries to be moved in, this can cause bugs. To avoid this run the following sed commands 
```
tar -xf  readline-8.1.2.tar.gz 
cd readline-8.1.2.tar 

sed -i '/MV.*old/d' Makefile.in
sed -i '/{OLDSUFF}/c:' support/shlib-install
```

![image](https://user-images.githubusercontent.com/61421800/204417948-57bfa230-3813-40fa-8fd2-0949603266d7.png)


Prepare realine for compilation, compile the package, and install the package

```
./configure --prefix=/usr    \
            --disable-static \
            --with-curses    \
            --docdir=/usr/share/doc/readline-8.1.2

make SHLIB_LIBS="-lncursesw"
make SHLIB_LIBS="-lncursesw" install
```

![image](https://user-images.githubusercontent.com/61421800/204418355-20f18e1f-7a68-4f51-a0a0-814a52808be6.png)

If desired install the documentation
```
install -v -m644 doc/*.{ps,pdf,html,dvi} /usr/share/doc/readline-8.1.2
```
![image](https://user-images.githubusercontent.com/61421800/204418417-7fcca7cc-de23-49dd-8b8a-592594228c87.png)

### M4-1.4.19
Extract the m4 package
```
tar -xf m4-1.4.19.tar.xz
cd m4-1.4.19.tar
```
![image](https://user-images.githubusercontent.com/61421800/204418516-4a4b7f91-1fdb-4725-be5a-b9b512d8f975.png)

Prepare m4 for compilation, and compile the package.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/204419572-61b224f1-21ff-4039-bf28-33b4398c07a5.png)

Test the results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204420507-4c780f41-e58b-4c27-8aa1-cfa5eea8078d.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/204420627-5ee1f4b3-e8b6-4a33-b24d-40d63978cddd.png)

### Bc-6.0.1

Extract the Bc package
```
tar -xf bc-6.0.1.tar.xz 
cd bc-6.0.1
```
![image](https://user-images.githubusercontent.com/61421800/204420714-cc17c380-8e71-4934-96e4-dad0a0b93587.png)

Prepare Bc for compilation, and compile the package
```
CC=gcc ./configure --prefix=/usr -G -O3 -r
make
```
![image](https://user-images.githubusercontent.com/61421800/204421010-a40a26fc-556d-4b19-b6ff-1d96d20a600f.png)

Test the package
```
make test
```
![image](https://user-images.githubusercontent.com/61421800/204421449-2a43a8ff-8861-4000-86c3-c7ddd697e00e.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/204421580-8b953c8a-2f84-4c4f-9e1b-4080594b037a.png)


### Flex-2.6.4

extract the flex package
```
tar -xf flex-2.6.4.tar.gz
cd flex-2.6.4
```
![image](https://user-images.githubusercontent.com/61421800/204421669-b25c266b-6fac-4e77-b0e0-2a6d1ee4a7f7.png)

Prepare flex for compilation, compile the package, and check the results 
```
./configure --prefix=/usr \
            --docdir=/usr/share/doc/flex-2.6.4 \
            --disable-static
make 
make check
```

![image](https://user-images.githubusercontent.com/61421800/204422818-8451bc22-c70d-4637-a77f-5c71aaa1645f.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/204422945-d04c6cd9-812d-4ec4-866f-c046b97368ee.png)


Create a symbolic link to flex
```
ln -sv flex /usr/bin/lex
```
![image](https://user-images.githubusercontent.com/61421800/204423004-f287ed47-6ea8-4e6a-bfb5-2528e2d4a9bc.png)

### Tcl-8.6.12
extract the tcl package and documentation 
```
tar -xf tcl8.6.12-src.tar.gz 
cd tcl8.6.12
```

![image](https://user-images.githubusercontent.com/61421800/204423817-2382e758-cc13-4144-bd7e-fa5c94e8f9ce.png)


Prepare tcl for compilation and build the package
```
SRCDIR=$(pwd)
cd unix
./configure --prefix=/usr           \
            --mandir=/usr/share/man
make

sed -e "s|$SRCDIR/unix|/usr/lib|" \
    -e "s|$SRCDIR|/usr/include|"  \
    -i tclConfig.sh

sed -e "s|$SRCDIR/unix/pkgs/tdbc1.1.3|/usr/lib/tdbc1.1.3|" \
    -e "s|$SRCDIR/pkgs/tdbc1.1.3/generic|/usr/include|"    \
    -e "s|$SRCDIR/pkgs/tdbc1.1.3/library|/usr/lib/tcl8.6|" \
    -e "s|$SRCDIR/pkgs/tdbc1.1.3|/usr/include|"            \
    -i pkgs/tdbc1.1.3/tdbcConfig.sh

sed -e "s|$SRCDIR/unix/pkgs/itcl4.2.2|/usr/lib/itcl4.2.2|" \
    -e "s|$SRCDIR/pkgs/itcl4.2.2/generic|/usr/include|"    \
    -e "s|$SRCDIR/pkgs/itcl4.2.2|/usr/include|"            \
    -i pkgs/itcl4.2.2/itclConfig.sh

unset SRCDIR
```
![image](https://user-images.githubusercontent.com/61421800/204424475-c5bc0ffe-3504-428d-b79b-483949a5d9d1.png)

Test the results
```
make test
```
![image](https://user-images.githubusercontent.com/61421800/204425250-4b770c64-1c68-4fbc-9077-76606b970ea2.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/204425479-2a8a0631-d260-4d56-a03e-0376d784c17e.png)


Make the installed library writable, install Tcl's headers, make the necessary symbolic link, and rename the man page. 
```
chmod -v u+w /usr/lib/libtcl8.6.so
make install-private-headers
ln -sfv tclsh8.6 /usr/bin/tclsh
mv /usr/share/man/man3/{Thread,Tcl_Thread}.3
```

![image](https://user-images.githubusercontent.com/61421800/204425532-da1f0964-3370-403b-8ff8-e0fda33b9be6.png)

If the documentation was downloaded, install it with the following commands

```
mkdir -v -p /usr/share/doc/tcl-8.6.12
cp -v -r  ../html/* /usr/share/doc/tcl-8.6.12
```
![image](https://user-images.githubusercontent.com/61421800/204425583-93a204c3-4217-49ca-97ca-a3e5decd6766.png)


### Expect-5.45.4
Extract the expect package
```
tar -xf expect5.45.4.tar.gz 
cd expect5.45.4
```

prepare expect for compilation, and build the package
```
./configure --prefix=/usr           \
            --with-tcl=/usr/lib     \
            --enable-shared         \
            --mandir=/usr/share/man \
            --with-tclinclude=/usr/include
make
```
![image](https://user-images.githubusercontent.com/61421800/204425873-6c6eb3dc-63a7-4143-87fc-d5d6ef095d6c.png)

Test the results 

```
make test
```
![image](https://user-images.githubusercontent.com/61421800/204426205-85ab97f3-f2d4-4f37-b703-122384e68a22.png)

Install the package
```
make install
ln -svf expect5.45.4/libexpect5.45.4.so /usr/lib
```
![image](https://user-images.githubusercontent.com/61421800/204426269-2560d44a-e368-4e43-a0f6-bb25081945dd.png)

### DejaGNU-1.6.3


Extract the DejaGNU package and create a dedicated build directory
```
tar -xf dejagnu-1.6.3.tar.gz 
cd dejagnu-1.6.3

mkdir -v build
cd       build
```
![image](https://user-images.githubusercontent.com/61421800/204426673-12bdb954-c546-4633-8dc6-f667984c88cb.png)

Prepare the DejaGNU for compilation, build, and install the package
```
../configure --prefix=/usr
makeinfo --html --no-split -o doc/dejagnu.html ../doc/dejagnu.texi
makeinfo --plaintext       -o doc/dejagnu.txt  ../doc/dejagnu.texi

make install
install -v -dm755  /usr/share/doc/dejagnu-1.6.3
install -v -m644   doc/dejagnu.{html,txt} /usr/share/doc/dejagnu-1.6.3
```

![image](https://user-images.githubusercontent.com/61421800/204427170-6562cbfb-0087-46af-ad39-adb49403f31c.png)

Test the results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204427322-7ce93e79-bd92-4015-999b-3d1ac5ee3e31.png)

### Binutils-2.39

Extract the binutils package again
```
tar -xf binutils-2.39.tar.xz 
cd binutils-2.39
```

Verify the PTYs are working correctly in the chroot environment
```
expect -c "spawn ls"
```
It should say `spawn ls` as the output 

![image](https://user-images.githubusercontent.com/61421800/204428796-2a98d96d-32c8-46bd-b57f-67d5ec6cea91.png)

Move to the build directory, delete all the contents of this directory
```
cd build 
```

![image](https://user-images.githubusercontent.com/61421800/204429009-de16752e-59d5-4a6a-9afd-84c5366009c0.png)

Prepare binutils for compilation, then build the package
```
../configure --prefix=/usr       \
             --sysconfdir=/etc   \
             --enable-gold       \
             --enable-ld=default \
             --enable-plugins    \
             --enable-shared     \
             --disable-werror    \
             --enable-64-bit-bfd \
             --with-system-zlib
make tooldir=/usr
```
![image](https://user-images.githubusercontent.com/61421800/204432425-7172f387-ce44-4638-acff-eb5948537417.png)

Test the results
```
make -k check
```

![image](https://user-images.githubusercontent.com/61421800/204437606-787055bf-4bed-4238-9c9c-03198945745f.png)

![image](https://user-images.githubusercontent.com/61421800/204437661-006fcfde-df18-4fb1-b0db-468f7a207d0c.png)

![image](https://user-images.githubusercontent.com/61421800/204437744-b2811cc7-76a7-4136-b670-6acffbe400ff.png)

![image](https://user-images.githubusercontent.com/61421800/204437815-4abbb0ce-9677-4572-adf6-e5ac66add2e0.png)

Install the package
```
make tooldir=/usr install
```

![image](https://user-images.githubusercontent.com/61421800/204438210-d5583d32-fbad-4bb5-b78b-8c437a6d6802.png)

Remove the static libraries 
```
rm -fv /usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes}.a
```

![image](https://user-images.githubusercontent.com/61421800/204438268-5f9a6823-5248-462b-8366-ced49fcb5dbe.png)

### GMP-6.2.1

Extract the gmp package, and create generic libraries by running the following 
```
tar -xf gmp-6.2.1.tar.xz 
cd gmp-6.2.1

cp -v configfsf.guess config.guess
cp -v configfsf.sub   config.sub
```

![image](https://user-images.githubusercontent.com/61421800/204555483-2ab3a63c-6eb8-4f55-8dd1-a4733c5efb08.png)


Prepare GMP for compilation, compile the package, and generate the html documentation 
```
./configure --prefix=/usr    \
            --enable-cxx     \
            --disable-static \
            --docdir=/usr/share/doc/gmp-6.2.1
make
make html 
``` 

![image](https://user-images.githubusercontent.com/61421800/204558968-8f8c26d2-22d6-4997-90ba-d5bcacaec159.png)

Test the results and make sure all the 197 tests passed
```
make check 2>&1 | tee gmp-check-log
awk '/# PASS:/{total+=$3} ; END{print total}' gmp-check-log
```
![image](https://user-images.githubusercontent.com/61421800/204560282-06f01eab-7138-4252-a4f4-13a79860dea9.png)


Install the package and documentation
```
make install
make install-html
```
![image](https://user-images.githubusercontent.com/61421800/204560638-ba70df43-59a3-4593-b434-81ebeee30de8.png)

### MPFR-4.1.0
Extract the MPFR package
```
tar -xf mpfr-4.1.0.tar.xz
cd mpfr-4.1.0
```
![image](https://user-images.githubusercontent.com/61421800/204560842-4b41a6cb-f0c2-47a7-a82f-036849694115.png)

Prepare the package for compilation, compile it, and generate the html documentation
```
./configure --prefix=/usr        \
            --disable-static     \
            --enable-thread-safe \
            --docdir=/usr/share/doc/mpfr-4.1.0

make
make html
```
![image](https://user-images.githubusercontent.com/61421800/204561912-d9c2845e-ea21-4bc5-9a40-305c7f8e404f.png)

Test the results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204562999-5bad0e77-5bd3-44a5-98c2-d702f93fe6f5.png)

![image](https://user-images.githubusercontent.com/61421800/204563105-05837ca1-8add-4bc9-b867-cd9918aa87fb.png)

Install the package and its documentation
```
make install
make install-html
```
![image](https://user-images.githubusercontent.com/61421800/204563348-657a9a96-1b96-4604-8298-71e55a61f305.png)

### MPC-1.2.1
extract the mpc package 
```
tar -xf mpc-1.2.1.tar.gz
cd mpc-1.2.1
```
![image](https://user-images.githubusercontent.com/61421800/204563473-0669a351-c2d5-4c26-b79c-1e08323f69f0.png)


```
./configure --prefix=/usr    \
            --disable-static \
            --docdir=/usr/share/doc/mpc-1.2.1
make 
make html
```
![image](https://user-images.githubusercontent.com/61421800/204563844-51475a81-a393-47f6-bfb9-0c1055205b02.png)

test the results 

```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204564255-cb95b9c6-c6bc-409c-9950-56ad4e2a2761.png)

install the package
```
make install
make install-html
```
![image](https://user-images.githubusercontent.com/61421800/204564346-c690d91b-908a-4240-b89e-1a35b25b1def.png)

### Attr-2.5.1
extract the package
```
tar -xf attr-2.5.1.tar.gz
cd attr-2.5.1
```
![image](https://user-images.githubusercontent.com/61421800/204564716-72f44ac7-4c33-42e3-8c5f-f098bf37b9bd.png)

prepare the package for compilation and compile it
```
./configure --prefix=/usr     \
            --disable-static  \
            --sysconfdir=/etc \
            --docdir=/usr/share/doc/attr-2.5.1

make
```
![image](https://user-images.githubusercontent.com/61421800/204565185-155193b0-4be4-4cc1-8698-b93e192557f0.png)

test the results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204565475-ff7c77e7-ba59-4b71-9109-ddf719f1a9fd.png)

Install the package
```
make install
```

![image](https://user-images.githubusercontent.com/61421800/204565585-dbe77db8-2b36-48b4-998f-42e58d17eed3.png)

### Acl-2.3.1
Extract the acl package
```
tar -xf acl-2.3.1.tar.xz
cd acl-2.3.1
```
![image](https://user-images.githubusercontent.com/61421800/204565939-4c39c209-4677-4531-a581-24f7046a7fb0.png)

prepare the package for compilation, compile it, and install the package
```
./configure --prefix=/usr         \
            --disable-static      \
            --docdir=/usr/share/doc/acl-2.3.1
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/204566426-2165386d-a71d-4216-8319-431b4c6bd8e2.png)

### Libcap-2.65

Extract the package and prevent static libraries from being installed
```
tar -xf libcap-2.65.tar.xz
cd libcap-2.65

sed -i '/install -m.*STA/d' libcap/Makefile
```
![image](https://user-images.githubusercontent.com/61421800/204567092-598c1e03-43a0-4b00-aae6-33c785bc2049.png)

compile the package
```
make prefix=/usr lib=lib
```
![image](https://user-images.githubusercontent.com/61421800/204567628-ea409c93-1116-4cf6-a8a1-4cf02ebcafe1.png)

test the results
```
make test
```
![image](https://user-images.githubusercontent.com/61421800/204567897-ab145f83-09bf-40d5-90f0-6bcdce9baa2c.png)

Install the package
```
make prefix=/usr lib=lib install
```
![image](https://user-images.githubusercontent.com/61421800/204568065-d62f3519-7976-40fe-b0ab-195090cde1c3.png)

### Shadow-4.12.2
Extract the package and then disable the installation of the groups program and its man pages
```
tar -xf shadow-4.12.2.tar.xz
cd shadow-4.12.2

sed -i 's/groups$(EXEEXT) //' src/Makefile.in
find man -name Makefile.in -exec sed -i 's/groups\.1 / /'   {} \;
find man -name Makefile.in -exec sed -i 's/getspnam\.3 / /' {} \;
find man -name Makefile.in -exec sed -i 's/passwd\.5 / /'   {} \;
```
![image](https://user-images.githubusercontent.com/61421800/204569658-c34bfe24-a6cf-44be-92b8-33ea07b50413.png)

Run the following to use SHA514 password encryption, change the /var/spool/mail location, and get rid of the /bin from sbin
```
sed -e 's:#ENCRYPT_METHOD DES:ENCRYPT_METHOD SHA512:' \
    -e 's:/var/spool/mail:/var/mail:'                 \
    -e '/PATH=/{s@/sbin:@@;s@/bin:@@}'                \
    -i etc/login.defs
```
![image](https://user-images.githubusercontent.com/61421800/204570445-c5a784cc-9e2b-4f38-8ca4-ed0ac77b314b.png)


Prepare the package for compilation, compile it, and then install the package 

```
touch /usr/bin/passwd
./configure --sysconfdir=/etc \
            --disable-static  \
            --with-group-name-max-length=32
make
make exec_prefix=/usr install
make -C man install-man
```
![image](https://user-images.githubusercontent.com/61421800/204571235-61eb569e-6f0a-4f68-a4f9-7fbc32d88506.png)

Enable shadowed passwords and enable shadowed group passwords
```
pwconv
grpconv
```
Change the default parameters, create the /etc/default/useradd, and set it so the mailbox files are not created by useradd 
```
mkdir -p /etc/default
useradd -D --gid 999
sed -i '/MAIL/s/yes/no/' /etc/default/useradd
```
![image](https://user-images.githubusercontent.com/61421800/204572186-6f8fec79-101d-43f4-9341-0e225de2d0bd.png)

Create the password for root that will be for the new LFS system _make sure to remember this password_
![image](https://user-images.githubusercontent.com/61421800/204572390-740a1894-3a99-4182-8682-9c227f3c7fc7.png)

### GCC-12.2.0
Extract the gcc package
```
tar -xf gcc-12.2.0.tar.xz 
cd gcc-12.2.0
```

change the default directory name for the 64-bit libraries
```
case $(uname -m) in
  x86_64)
    sed -e '/m64=/s/lib64/lib/' \
        -i.orig gcc/config/i386/t-linux64
  ;;
esac
```
![image](https://user-images.githubusercontent.com/61421800/204574161-5749fdc3-4a7c-4710-9997-9689307a1207.png)

create a build directory if there isn't one already, if there are contents delete them 

![image](https://user-images.githubusercontent.com/61421800/204574451-59c13b93-4a05-4adb-a7e6-99077e023fc9.png)

Prepare gcc for compilation and compile the package
```
time { ../configure --prefix=/usr            \
             LD=ld                    \
             --enable-languages=c,c++ \
             --disable-multilib       \
             --disable-bootstrap      \
             --with-system-zlib && make; }
```

![image](https://user-images.githubusercontent.com/61421800/204671783-8d3bac75-102b-4b3f-bdbd-54cfb25216d5.png)

One of the tests can exhaust the default stack, increase the stack size prior to running the test. 
```
ulimit -s 32768
```
![image](https://user-images.githubusercontent.com/61421800/204672185-9571bc98-678f-48f0-ac4a-6f50cbcd0de8.png)

Next test the results as a non-privileged user
```
chown -Rv tester .
su tester -c "PATH=$PATH make -k check"
```

To receive a summary of the test suite results run the following 
```
../contrib/test_summary
```