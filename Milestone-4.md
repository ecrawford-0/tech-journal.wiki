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
In the libstdc++ tests there were 2 unexpected failures which seemed to be due my laptop which was housing the vm, closing and going to sleep which seemed make the tests fail

![image](https://user-images.githubusercontent.com/61421800/204861839-2be0a82d-468d-415e-899e-a163a8fa0b2d.png)

To receive a summary of the test suite results run the following. To only get the summaries grep the results  
```
../contrib/test_summary | grep -A7 Summ.
```
[Here](https://raw.githubusercontent.com/ecrawford-0/tech-journal/master/LFS/milstone-4/GCC-test-results) are summaries of the results to all my tests. [Here](https://raw.githubusercontent.com/ecrawford-0/tech-journal/master/LFS/milstone-4/GCC-test-results-full) are the full results from the tests. Compare results against these resources: 

- [https://www.linuxfromscratch.org/lfs/build-logs/11.2/](https://www.linuxfromscratch.org/lfs/build-logs/11.2/)
- [https://gcc.gnu.org/ml/gcc-testresults/](https://gcc.gnu.org/ml/gcc-testresults/) 

Install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/204941188-aba8cfed-5ce6-4d9b-8a5c-afb90fa8517b.png)

Change the ownership of the GCC build directory back to root, create a symlink required for FHS, and add compatibility symlink to enable building programs with LTO.
```
chown -v -R root:root \
    /usr/lib/gcc/$(gcc -dumpmachine)/12.2.0/include{,-fixed}

ln -svr /usr/bin/cpp /usr/lib

ln -sfv ../../libexec/gcc/$(gcc -dumpmachine)/12.2.0/liblto_plugin.so \
        /usr/lib/bfd-plugins/
```
![image](https://user-images.githubusercontent.com/61421800/204941482-4504a778-7b0e-4c50-a5a0-e235bfa485bc.png)

Run sanity check to make sure everything is working as expected
```
echo 'int main(){}' > dummy.c
cc dummy.c -v -Wl,--verbose &> dummy.log
readelf -l a.out | grep ': /lib'
```
The following screenshots shows no errors.

![image](https://user-images.githubusercontent.com/61421800/204941619-487be6e3-5330-491c-aa2a-f2bd9642c2c7.png)

Make sure the start file is correct, the output should say everything succeeded
```
grep -o '/usr/lib.*/crt[1in].*succeeded' dummy.log
```
![image](https://user-images.githubusercontent.com/61421800/204941803-44264d75-396f-4907-b497-16af4d9cb39d.png)

Verify the compiler is searching for the correct header files
```
grep -B4 '^ /usr/include' dummy.log
```
![image](https://user-images.githubusercontent.com/61421800/204942012-c46e0244-127c-4277-851b-2605591abb3a.png)

Verify the new linker is being used with the correct search paths
```
grep 'SEARCH.*/usr/lib' dummy.log |sed 's|; |\n|g'
```
![image](https://user-images.githubusercontent.com/61421800/204942131-19d93bd4-d9df-4dda-a7ea-f31a13606275.png)

Make sure the correct libc is used and succeeded to open
```
grep "/lib.*/libc.so.6 " dummy.log
```
![image](https://user-images.githubusercontent.com/61421800/204942282-694e62b7-6217-4e3f-871e-1066e8b22119.png)

Make sure GCC is using the correct dynamic linker 
```
grep found dummy.log
```
![image](https://user-images.githubusercontent.com/61421800/204942573-efef408f-fda8-4482-8a66-39b7654b121e.png)

Once everything is working correctly, clean up the test files
```
rm -v dummy.c a.out dummy.log
```
![image](https://user-images.githubusercontent.com/61421800/204942662-906fe065-2af0-4673-b287-fb003da9680e.png)
Lastly remove a misplaced file

```
mkdir -pv /usr/share/gdb/auto-load/usr/lib
mv -v /usr/lib/*gdb.py /usr/share/gdb/auto-load/usr/lib
```
![image](https://user-images.githubusercontent.com/61421800/204942781-4c713335-943b-4e48-b0f9-3cf7a277d855.png)

### Pkg-config-0.29.2
Extract pkg config 
```
tar -xf pkg-config-0.29.2.tar.gz 
cd  pkg-config-0.29.2.tar.gz 
``` 
![image](https://user-images.githubusercontent.com/61421800/204943012-eef11347-03cf-4501-bd0a-d1842aab59dc.png)

Prepare the package for compilation and compile it
```
./configure --prefix=/usr              \
            --with-internal-glib       \
            --disable-host-tool        \
            --docdir=/usr/share/doc/pkg-config-0.29.2
make

```
![image](https://user-images.githubusercontent.com/61421800/204943583-1397ac1a-5446-4ed4-be3d-cdad8f97540a.png)

Test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204943645-75a1f0ea-9a37-4aad-8249-2735491ca6ec.png)

Install  the package 
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/204943681-22612ce9-4220-495b-a011-9a32570f9361.png)

### Ncurses-6.3

Extract the ncurses package
```
tar -xf ncurses-6.3.tar.gz 
cd ncurses-6.3
```

Prepare ncurses for compilation, and compile the package 
```
./configure --prefix=/usr           \
            --mandir=/usr/share/man \
            --with-shared           \
            --without-debug         \
            --without-normal        \
            --with-cxx-shared       \
            --enable-pc-files       \
            --enable-widec          \
            --with-pkg-config-libdir=/usr/lib/pkgconfig
make
```
![image](https://user-images.githubusercontent.com/61421800/204944474-500e90ce-d155-4442-b6ea-b74166b4bf59.png)

The installation of this package will overwrite libncursesw.so.6.3, so install the package with DESTDIR and replace the library file.

```
make DESTDIR=$PWD/dest install
install -vm755 dest/usr/lib/libncursesw.so.6.3 /usr/lib
rm -v  dest/usr/lib/libncursesw.so.6.3
cp -av dest/* /
```
![image](https://user-images.githubusercontent.com/61421800/204944571-2068f345-aca7-490c-bd1c-d12e5e6098c4.png)

Make it so applications will link with wide-character libraries using symlinks and linker scripts
```
for lib in ncurses form panel menu ; do
    rm -vf                    /usr/lib/lib${lib}.so
    echo "INPUT(-l${lib}w)" > /usr/lib/lib${lib}.so
    ln -sfv ${lib}w.pc        /usr/lib/pkgconfig/${lib}.pc
done
```
![image](https://user-images.githubusercontent.com/61421800/204944712-4715fd64-b277-45d5-bd29-8fb86bdb99ac.png)

Make sure old applications that look for lcurses are still buildable

```
rm -vf                     /usr/lib/libcursesw.so
echo "INPUT(-lncursesw)" > /usr/lib/libcursesw.so
ln -sfv libncurses.so      /usr/lib/libcurses.so
```
![image](https://user-images.githubusercontent.com/61421800/204944932-dd01d6bd-49ad-4496-ad01-5e672d6b61f0.png)

Install ncurses documentation 

```
mkdir -pv      /usr/share/doc/ncurses-6.3
cp -v -R doc/* /usr/share/doc/ncurses-6.3
```
![image](https://user-images.githubusercontent.com/61421800/204944984-e56e48fe-62ef-4422-b239-0576611e19ca.png)

### Sed-4.8

Extract sed package
```
tar -xf sed-4.8
cd sed-4.8
```

Prepare sed for installation, compile the package, and generate the html documentation 

```
./configure --prefix=/usr
make
make html
```
![image](https://user-images.githubusercontent.com/61421800/204945665-b8f3a328-a1ae-4d13-96c6-94a8b107fd02.png)

Test the results
```
chown -Rv tester .
su tester -c "PATH=$PATH make check"
```

![image](https://user-images.githubusercontent.com/61421800/204946123-50ea234c-f613-4723-ad24-fdc063a2a2d2.png)

Install the package and documentation
```
make install
install -d -m755           /usr/share/doc/sed-4.8
install -m644 doc/sed.html /usr/share/doc/sed-4.8
```
![image](https://user-images.githubusercontent.com/61421800/204946197-3b96ff9a-cada-4fac-a934-9758581bb5a6.png)

### Psmisc-23.5
Extract the psmisc package
```
tar -xf
cd 
```

![image](https://user-images.githubusercontent.com/61421800/204946455-44f03d2f-1748-4432-a026-85cd4295d6e0.png)

Prepare the package for compilation, compile it and install the package
```
./configure --prefix=/usr
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/204946651-4b12c8e7-f1f4-441e-a8f9-511c494b204e.png)

### Gettext-0.21
Extract the gettext package
```
tar gettext-0.21.tar.gz
cd gettext-0.21
```

Prepare the package for compilation and compile the package
```
./configure --prefix=/usr    \
            --disable-static \
            --docdir=/usr/share/doc/gettext-0.21
make
```

![image](https://user-images.githubusercontent.com/61421800/204959224-8dfc437f-0b47-4847-b6a5-9731c79e91f1.png)

test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204961151-def4b5f6-f6e1-476b-beac-6f5959284512.png)


Install the package
```
make install
chmod -v 0755 /usr/lib/preloadable_libintl.so
```
![image](https://user-images.githubusercontent.com/61421800/204961404-f9b2e6be-ea78-4fbd-92ab-1b76507f87c7.png)

### Bison-3.8.2
Extract the package
```
tar -xf bison-3.8.2.tar.xz 
cd bison-3.8.2
```

Prepare the package for compilation, and compile the package
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/204961879-40140214-7217-4cdc-9a04-e882f99c85c5.png)

test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/204967196-f73c4326-deaf-44d0-9722-1c0635f67764.png)

Install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/204967249-60e3a58d-1b2c-456e-9fdc-d22baab6263f.png)


### Grep-3.7
Extract the grep package
```
tar -xf grep-3.7.tar.xz
cd grep-3.7
```
Prepare the package for compilation, and compile it
```
./configure --prefix=/usr
make 
```
![image](https://user-images.githubusercontent.com/61421800/205071295-b00da4a3-656b-4e64-a18f-1d7311a3ef38.png)

Test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205074374-82351eef-9b3f-4913-9253-c6e43c7c4d41.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205074479-07c11030-5ad4-49e1-aadf-e11e3e988251.png)

### Bash-5.1.16
Extract the bash package
```
tar -xf bash-5.1.16.tar.gz 
cd bash-5.1.16
```
Prepare the package for compilation, and compile the package 
```
./configure --prefix=/usr                      \
            --docdir=/usr/share/doc/bash-5.1.16 \
            --without-bash-malloc              \
            --with-installed-readline
make 
```

![image](https://user-images.githubusercontent.com/61421800/205077740-dd06fc01-77aa-4e9a-bb15-fccbd5ffa32f.png)

Run the test suite
```
chown -Rv tester .

su -s /usr/bin/expect tester << EOF
set timeout -1
spawn make tests
expect eof
lassign [wait] _ _ _ value
exit $value
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205087922-4e16b8e0-6a60-46b1-a47e-54157332ac00.png)

Install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205088157-2a478072-c0e9-4bea-a296-d3bd5b5e8b44.png)

Run the bash program
```
exec /usr/bin/bash --login
```
![image](https://user-images.githubusercontent.com/61421800/205088351-7da88627-fbb0-40df-b93f-a4e37b71db92.png)

### Libtool-2.4.7
Extract the package
```
tar -xf libtool-2.4.7.tar.xz
cd libtool-2.4.7
```

Prepare the package for compilation and compile it. 
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205089575-2ae7641f-f027-450c-86af-48e1391eb303.png)

test the results, note that 5 tests are known to fail, but all tests should succeed after automake is installed. 
```
time make check
```

![image](https://user-images.githubusercontent.com/61421800/205096679-439697f9-4eac-4600-adff-fd079d35d808.png)

install the package and remove a static library 
```
make install
rm -fv /usr/lib/libltdl.a
```
![image](https://user-images.githubusercontent.com/61421800/205097083-42498eb8-e964-4609-b90f-a523ff230adc.png)

### GDBM-1.23
Extract the GDBM package
```
tar -xf gdbm-1.23.tar.gz 
cd gdbm-1.23.tar
```

prepare the package for compilation and compile it
```
./configure --prefix=/usr    \
            --disable-static \
            --enable-libgdbm-compat
make
```
![image](https://user-images.githubusercontent.com/61421800/205098916-72eb9565-3b50-428d-b489-ecbc1ef3a31f.png)

test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205099603-7c1768d1-9e2b-4c19-a1d0-ba75ce40825a.png)

Install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205099673-0e3f789a-2395-4b53-b65c-946b3b6e48f8.png)

### Gperf-3.1
Extract the gperf package
```
tar -xf gperf-3.1.tar.gz
cd gperf-3.1
```

Configure the package for compilation, and compile it
```
./configure --prefix=/usr --docdir=/usr/share/doc/gperf-3.1
make 
```

![image](https://user-images.githubusercontent.com/61421800/205100666-9298964c-4c45-4726-bee7-d5b4fe4b174f.png)

Test the results 
```
make -j1 check
```
![image](https://user-images.githubusercontent.com/61421800/205100769-01a260d2-e854-4e1e-9402-eb29057d9768.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205100829-9252a631-1056-423e-a3c8-68572bcc3fd7.png)

### Expat-2.5.0
Extract the expat package
```
tar -xf expat-2.5.0.tar.xz
cd expat-2.5.0
```
prepare the package for compilation, and compile it.
```
./configure --prefix=/usr    \
            --disable-static \
            --docdir=/usr/share/doc/expat-2.5.0
make
```
![image](https://user-images.githubusercontent.com/61421800/205101945-e4fbffd7-8d2a-4887-bd4c-63f2f594e0fa.png)
Test the package
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205102172-36e5b822-f149-49c7-8ef8-b8fa16a4e54b.png)


Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205102348-9c759e01-7c63-4a5d-9591-db14e0bad012.png)

Install the documentation
```
install -v -m644 doc/*.{html,css} /usr/share/doc/expat-2.5.0
```
![image](https://user-images.githubusercontent.com/61421800/205102442-90e07249-fd96-4955-a7f3-144c45767cf1.png)

### Inetutils-2.3
Extract the inetutils package
```
tar -xf inetutils-2.3.tar.xz
cd inetutils-2.3.tar.xz
```
prepare the package for compilation, and compile it
```
./configure --prefix=/usr        \
            --bindir=/usr/bin    \
            --localstatedir=/var \
            --disable-logger     \
            --disable-whois      \
            --disable-rcp        \
            --disable-rexec      \
            --disable-rlogin     \
            --disable-rsh        \
            --disable-servers
make
```
![image](https://user-images.githubusercontent.com/61421800/205103503-bcb005ac-860b-4748-be29-4d8c0b788ce3.png)

test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205103581-63c164c7-83cd-4b7a-bb9a-94b0479d9a08.png)

install the package and move a program to the correct location
```
make install
mv -v /usr/{,s}bin/ifconfig
```
![image](https://user-images.githubusercontent.com/61421800/205103796-dd41afc1-4aef-448d-a28e-5b7bca8e838a.png)


### Less-590
Extract the package
```
tar -xf less-590.tar.gz
cd less-590
```
prepare the package for compilation, compile it, and install it.
```
./configure --prefix=/usr --sysconfdir=/etc
make
make install
```
![image](https://user-images.githubusercontent.com/61421800/205104274-15ae9955-d016-44b6-8e7c-ee26e1c48631.png)

### Perl-5.36.0

Extract the perl package. Then run the following commands so perl will use libraries installed on the system
```
tar -xf perl-5.36.0.tar.xz
cd perl-5.36.0

export BUILD_ZLIB=False
export BUILD_BZIP2=0
```
![image](https://user-images.githubusercontent.com/61421800/205113862-0c5b6e14-1fef-4786-8405-e3616509deb5.png)

Prepare the package for compilation and compile it.
```
sh Configure -des                                         \
             -Dprefix=/usr                                \
             -Dvendorprefix=/usr                          \
             -Dprivlib=/usr/lib/perl5/5.36/core_perl      \
             -Darchlib=/usr/lib/perl5/5.36/core_perl      \
             -Dsitelib=/usr/lib/perl5/5.36/site_perl      \
             -Dsitearch=/usr/lib/perl5/5.36/site_perl     \
             -Dvendorlib=/usr/lib/perl5/5.36/vendor_perl  \
             -Dvendorarch=/usr/lib/perl5/5.36/vendor_perl \
             -Dman1dir=/usr/share/man/man1                \
             -Dman3dir=/usr/share/man/man3                \
             -Dpager="/usr/bin/less -isR"                 \
             -Duseshrplib                                 \
             -Dusethreads
make
```
![image](https://user-images.githubusercontent.com/61421800/205116919-6194a928-6d97-426c-9212-bf9817207714.png)

Test the results, this can take up to 11 SBUs, speed it up by adding -j4 to it
```
time make -j4 test
```
![image](https://user-images.githubusercontent.com/61421800/205146847-6ac16746-c51c-4079-93ba-21b380ae9b20.png)

Install the package and clean up 
```
make install
unset BUILD_ZLIB BUILD_BZIP2
```
![image](https://user-images.githubusercontent.com/61421800/205147198-a48438a7-3710-4481-860f-f6fb97fd789a.png)

### XML::Parser-2.46
Extract the package
```
tar -xf XML-Parser-2.46.tar.gz 
cd XML-Parser-2.46
```
Prepare the package for compilation, and compile it.
```
perl Makefile.PL
make
```
![image](https://user-images.githubusercontent.com/61421800/205147543-c558e930-47ba-4b0a-aa10-89b60b657b74.png)

Run tests
```
time make test
```
![image](https://user-images.githubusercontent.com/61421800/205147858-8ec7ace2-9898-4f26-9ba8-e772bace046e.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205147902-ee36dbd2-9743-413a-8199-af7f3988ce3d.png)

### Intltool-0.51.0
Extract the package
```
tar -xf intltool-0.51.0.tar.gz
cd intltool-0.51.0.tar.gz
```
Fix an error caused by perl
```
sed -i 's:\\\${:\\\$\\{:' intltool-update.in
```
![image](https://user-images.githubusercontent.com/61421800/205148103-5dab94f3-855f-4af8-a288-c27170f56d5d.png)

Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205148192-e90fafd3-fc99-475f-ba4b-d2440d0b809b.png)

Run the tests
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205148301-c0503dd5-205f-4b7f-b5cd-b3ff65a3ca32.png)

Install the package
```
make install
install -v -Dm644 doc/I18N-HOWTO /usr/share/doc/intltool-0.51.0/I18N-HOWTO
```
![image](https://user-images.githubusercontent.com/61421800/205148380-6f0d25ce-dda3-4ebd-8b54-df64c42143a9.png)


### Autoconf-2.71
Extract the package
```
tar -xf autoconf-2.71.tar.xz
cd autoconf-2.71.tar.xz
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205148698-db5c7ec5-9977-4e02-b5aa-73c82d400397.png)

Test the results
```
time make -j4 check
```
![image](https://user-images.githubusercontent.com/61421800/205162255-dd512324-a889-4b93-82ed-5267b3b03b32.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205162348-3b1430b3-2db9-496b-99cb-a812e71b75a5.png)

### Automake-1.16.5
Extract the package
```
tar -xf automake-1.16.5.tar.xz
cd automake-1.16.5.tar.xz
```

Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr --docdir=/usr/share/doc/automake-1.16.5
make

```
![image](https://user-images.githubusercontent.com/61421800/205162659-b88f9686-fa52-466c-812d-cd827c010ca3.png)

Run the tests
```
time make -j4 check
```
![image](https://user-images.githubusercontent.com/61421800/205174688-4a9431d8-2282-4742-9645-a91d675547b3.png)


Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205174948-e5b81680-330e-4370-bee0-ce26d1d44ba0.png)

### OpenSSL-3.0.5
Extract the package
```
tar -xf openssl-3.0.5.tar.gz
cd openssl-3.0.5.tar.gz
```

Prepare the package for compilation, and compile it.
```
./config --prefix=/usr         \
         --openssldir=/etc/ssl \
         --libdir=lib          \
         shared                \
         zlib-dynamic
make

```
![image](https://user-images.githubusercontent.com/61421800/205180249-56e6cc1a-87cb-4f50-b7c1-5c3b1cdcbdd0.png)

test the results
```
make test
```
![image](https://user-images.githubusercontent.com/61421800/205188098-27c9d6a0-36c8-4ccd-8c29-2d3ca2695792.png)

Install the package and add the version documentary directory name
```
sed -i '/INSTALL_LIBS/s/libcrypto.a libssl.a//' Makefile
make MANSUFFIX=ssl install
mv -v /usr/share/doc/openssl /usr/share/doc/openssl-3.0.5
```
![image](https://user-images.githubusercontent.com/61421800/205191173-2a2c0c96-530e-482e-8b28-054adae34496.png)


### Kmod-30
Extract the package
```
tar -xf kmod-30.tar.xz
cd kmod-30
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr          \
            --sysconfdir=/etc      \
            --with-openssl         \
            --with-xz              \
            --with-zstd            \
            --with-zlib
make
```
![image](https://user-images.githubusercontent.com/61421800/205194201-7daf20be-8f0f-468a-8ee3-cdd19260e606.png)

Install the package and create symlinks
```
make install

for target in depmod insmod modinfo modprobe rmmod; do
  ln -sfv ../bin/kmod /usr/sbin/$target
done

ln -sfv kmod /usr/bin/lsmod
```
![image](https://user-images.githubusercontent.com/61421800/205194251-cd3ae69f-f5d1-48fe-ae78-a0d717262691.png)

### Libelf from Elfutils-0.187
Extract the elfutils package
```
tar -xf elfutils-0.187.tar.bz2 
cd elfutils-0.187.tar.bz2 
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr                \
            --disable-debuginfod         \
            --enable-libdebuginfod=dummy
make
```
![image](https://user-images.githubusercontent.com/61421800/205195532-62a29312-27fb-48e6-baff-02c254be29bc.png)

Test the results
```
time make check
```

Only install libelf
```
make -C libelf install
install -vm644 config/libelf.pc /usr/lib/pkgconfig
rm /usr/lib/libelf.a
```
![image](https://user-images.githubusercontent.com/61421800/205196074-94c96ea4-ef26-46b4-a39f-3a1fb096f5c7.png)


### Libffi-3.4.2
Extract the libffi package
```
tar -xf libffi-3.4.2.tar.gz
cd libffi-3.4.2.tar.gz
```

prepare the package for compilation, and compile it.
```
./configure --prefix=/usr          \
            --disable-static       \
            --with-gcc-arch=native \
            --disable-exec-static-tram
make
```
![image](https://user-images.githubusercontent.com/61421800/205196337-e5a71683-b2e6-4e96-ab4b-8f56bfcd0bc7.png)

test the results 
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205197697-38c8ae76-29fa-47de-abf2-a7e615bf4632.png)

install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205197727-5a512129-6ecb-4654-8ef9-927af276285a.png)

### Python-3.10.7
Extract the python package
```
tar -xf Python-3.10.7.tar.xz 
cd Python-3.10.7
```
Prepare the package for compilation, compile it, and install it.
```
./configure --prefix=/usr        \
            --enable-shared      \
            --with-system-expat  \
            --with-system-ffi    \
            --enable-optimizations
make
make install
```


Run the following to supress errors when running pip as root
```
cat > /etc/pip.conf << EOF
[global]
root-user-action = ignore
disable-pip-version-check = true
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205200293-dad65fc3-6394-4afd-b8c8-001085a14ad3.png)

Install documentation
```
install -v -dm755 /usr/share/doc/python-3.10.7/html

tar --strip-components=1  \
    --no-same-owner       \
    --no-same-permissions \
    -C /usr/share/doc/python-3.10.7/html \
    -xvf ../python-3.10.7-docs-html.tar.bz2
``` 

![image](https://user-images.githubusercontent.com/61421800/205200442-a489968c-6455-46f9-9929-14d5945db355.png)

### Wheel-0.37.1
Extract the wheel package
```
tar -xf wheel-0.37.1.tar.gz
cd wheel-0.37.1
```
Install wheel
```
pip3 install --no-index $PWD
```
![image](https://user-images.githubusercontent.com/61421800/205200596-1d8dc09c-b1c8-42e3-989e-c3a41ca78cc7.png)

### Ninja-1.11.0
Extract the ninja package
```
tar -xf ninja-1.11.0.tar.gz
cd ninja-1.11.0.tar.gz
```

Limit how many processes ninja can run in parallel.
```
export NINJAJOBS=4
```

Add capability to use the environment variable NINJAJOBS
```
sed -i '/int Guess/a \
  int   j = 0;\
  char* jobs = getenv( "NINJAJOBS" );\
  if ( jobs != NULL ) j = atoi( jobs );\
  if ( j > 0 ) return j;\
' src/ninja.cc
```

Build ninja
```
python3 configure.py --bootstrap
```
![image](https://user-images.githubusercontent.com/61421800/205201278-dfe87e2c-fc22-4d06-91bb-fdbe13aedf59.png)


Test the results
```
./ninja ninja_test
./ninja_test --gtest_filter=-SubprocessTest.SetWithLots
```
![image](https://user-images.githubusercontent.com/61421800/205201485-b7da6ba8-6380-4817-92ee-730ce12cfe83.png)

Install the package
```
install -vm755 ninja /usr/bin/
install -vDm644 misc/bash-completion /usr/share/bash-completion/completions/ninja
install -vDm644 misc/zsh-completion  /usr/share/zsh/site-functions/_ninja
```

![image](https://user-images.githubusercontent.com/61421800/205201564-bcd53e85-4b16-4341-928b-20585f6a09f4.png)

### Meson-0.63.1
Extract the meson package
```
tar -xf meson-0.63.1.tar.gz
cd meson-0.63.1.tar.gz
```
compile the package with the following command
```
pip3 wheel -w dist --no-build-isolation --no-deps $PWD
```

Install the package
```
pip3 install --no-index --find-links dist meson
install -vDm644 data/shell-completions/bash/meson /usr/share/bash-completion/completions/meson
install -vDm644 data/shell-completions/zsh/_meson /usr/share/zsh/site-functions/_meson
```
![image](https://user-images.githubusercontent.com/61421800/205201804-e512f114-216b-4efe-9396-40215e76536d.png)


### Coreutils-9.1
Extract the package
```
tar -xf coreutils-9.1.tar.xz
cd coreutils-9.1.tar.xz
```
Apply the patch
```
patch -Np1 -i ../coreutils-9.1-i18n-1.patch
```
![image](https://user-images.githubusercontent.com/61421800/205201973-62ff09b8-1692-4986-b1ba-ed8b785549d3.png)

Prepare the package for compilation, and compile it.
```
autoreconf -fiv
FORCE_UNSAFE_CONFIGURE=1 ./configure \
            --prefix=/usr            \
            --enable-no-install-program=kill,uptime
make
```
![image](https://user-images.githubusercontent.com/61421800/205203063-7e77d90f-45e8-4535-a04a-9f618d2728be.png)

Run the tests as root
```
make NON_ROOT_USERNAME=tester check-root
```
![image](https://user-images.githubusercontent.com/61421800/205203190-19de57de-4cf8-41a8-aa37-d11ef8dc757e.png)

Then run the tests as a non root user. Add a temporary group and make the tester user part of it, note that the sort-NaN-infloop test is known to fail with GCC-12.
```
echo "dummy:x:102:tester" >> /etc/group
chown -Rv tester . 
su tester -c "PATH=$PATH make RUN_EXPENSIVE_TESTS=yes check"
```

Remove the temporary group
```
sed -i '/dummy/d' /etc/group
```
![image](https://user-images.githubusercontent.com/61421800/205206149-e9c258d3-b7a2-4b09-a742-2c9f0ee8a503.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205206181-d57a9548-6380-4351-9ef6-21aaaf1031e1.png)

Move programs to correct locations
```
mv -v /usr/bin/chroot /usr/sbin
mv -v /usr/share/man/man1/chroot.1 /usr/share/man/man8/chroot.8
sed -i 's/"1"/"8"/' /usr/share/man/man8/chroot.8
```
![image](https://user-images.githubusercontent.com/61421800/205206226-53b4f8ae-e542-44f6-93a9-fea221f2085b.png)

### Check-0.15.2
Extract the package
```
tar -xf check-0.15.2.tar.gz
cd check-0.15.2
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr --disable-static
make
```
![image](https://user-images.githubusercontent.com/61421800/205206458-b53f95ff-97d1-43e5-81e6-782b9d065c0b.png)

Test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205208085-b8cab270-ea1c-44f0-843c-13b82e3312bf.png)

Install the package
```
make docdir=/usr/share/doc/check-0.15.2 install
```
![image](https://user-images.githubusercontent.com/61421800/205208205-f3af8bdf-845d-4c89-afbe-63271853049c.png)


### Diffutils-3.8
Extract the package
```
tar -xf diffutils-3.8.tar.xz
cd diffutils-3.8
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205208622-f4ee6dcb-33db-482f-b6a0-2faec4a1010c.png)

test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205209066-2f14de75-d378-47cf-8646-fa3dae395b90.png)

install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205209116-8a617e84-111f-4f95-a8b3-81123228e914.png)

### Gawk-5.1.1
Extract the package
```
tar -xf gawk-5.1.1.tar.xz
cd gawk-5.1.1
```

Make sure unneeded files are not installed 
```
sed -i 's/extras//' Makefile.in
```
![image](https://user-images.githubusercontent.com/61421800/205209258-a42babba-c11d-483b-ae3d-f4e7e8659bf6.png)

Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205209542-4a7f1e1e-b537-4070-9db6-eb90785dee69.png)

test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205209740-39e11138-3300-446b-9c1f-f957d3f041e8.png)

install the package and documentation
```
make install
mkdir -pv                                   /usr/share/doc/gawk-5.1.1
cp    -v doc/{awkforai.txt,*.{eps,pdf,jpg}} /usr/share/doc/gawk-5.1.1
```
![image](https://user-images.githubusercontent.com/61421800/205209838-cfbd0806-9003-402f-a53e-3110712288c8.png)

### Findutils-4.9.0
Extract the package```
tar -xf findutils-4.9.0.tar.xz
cd findutils-4.9.0
```
Prepare the package for compilation, and compile it.
```
case $(uname -m) in
    i?86)   TIME_T_32_BIT_OK=yes ./configure --prefix=/usr --localstatedir=/var/lib/locate ;;
    x86_64) ./configure --prefix=/usr --localstatedir=/var/lib/locate ;;
esac

make
```
![image](https://user-images.githubusercontent.com/61421800/205210729-b7b4e850-bbbc-48f9-95d7-ff4198e00ead.png)

test the results
```
chown -Rv tester .
time su tester -c "PATH=$PATH make check"
```
![image](https://user-images.githubusercontent.com/61421800/205211362-ad5300c3-fa34-4194-a261-898f9e81d26b.png)

![image](https://user-images.githubusercontent.com/61421800/205211387-9d3b8c41-25a6-43b6-9d0b-f9426aaf2389.png)

install the package
```
make install
```

![image](https://user-images.githubusercontent.com/61421800/205211435-aade1701-e692-4ebd-93c2-8b2aa0162d6c.png)

### Groff-1.22.4
Extract the package
```
tar -xf groff-1.22.4.tar.gz
cd groff-1.22.4
```
Prepare the Groff package for compilation, compile it, and install the package. Make sure to change the <paper_size> to be the default paper size in your country. For US users this will be Letter 
```
PAGE=Letter ./configure --prefix=/usr
make -j1
make install
```
![image](https://user-images.githubusercontent.com/61421800/205212252-43cd8934-ec4c-47c8-bd44-a6b3b87381cb.png)



### GRUB-2.06
Extract the package
```
tar -xf grub-2.06.tar.xz
cd grub-2.06
```
Prepare the package for compilation, compile it, and install it. It isn't recommended to use the test suite since most tests depend on packages that aren't available 
```
./configure --prefix=/usr          \
            --sysconfdir=/etc      \
            --disable-efiemu       \
            --disable-werror
make

make install
mv -v /etc/bash_completion.d/grub /usr/share/bash-completion/completions
```

![image](https://user-images.githubusercontent.com/61421800/205213240-95cf2c0d-74e7-4c5a-bf6a-bfa4886777f1.png)

### Gzip-1.12
Extract the gzip package
```
tar -xf gzip-1.12.tar.xz
cd gzip-1.12.tar.xz
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make

```
![image](https://user-images.githubusercontent.com/61421800/205213603-6edad30d-eb98-4aa2-8e5c-871e346847d0.png)

Test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205213906-d5f23b42-142c-41ad-8834-3e3a076b4e59.png)

Install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205213943-26b63628-9b06-48a4-a504-957e714190d9.png)

### IPRoute2-5.19.0
Extract the package
```
tar -xf iproute2-5.19.0.tar.xz
cd iproute2-5.19.0
```
During installation a directory for the arpd package may be installed, prevent this from running the following command
```
sed -i /ARPD/d Makefile
rm -fv man/man8/arpd.8
```
![image](https://user-images.githubusercontent.com/61421800/205214051-0d4f9c30-7711-431c-87c6-d11e73e61379.png)

Compile the package and install the package, and install the documentation 
```
make NETNS_RUN_DIR=/run/netns
make SBINDIR=/usr/sbin install

mkdir -pv             /usr/share/doc/iproute2-5.19.0
cp -v COPYING README* /usr/share/doc/iproute2-5.19.0
```
![image](https://user-images.githubusercontent.com/61421800/205214265-291d919e-53c3-4722-9155-420538fe94fd.png)

### Kbd-2.5.1
Extract the package
```
tar -xf kbd-2.5.1.tar.xz
cd kbd-2.5.1
```

Apply the patch fixes
```
patch -Np1 -i ../kbd-2.5.1-backspace-1.patch
```
Remove redundant resizecons program
```
sed -i '/RESIZECONS_PROGS=/s/yes/no/' configure
sed -i 's/resizecons.8 //' docs/man/man8/Makefile.in
```
![image](https://user-images.githubusercontent.com/61421800/205214536-ce731aba-fe25-4f2e-976f-1f7b0c9c58f7.png)


Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr --disable-vlock
make
```
![image](https://user-images.githubusercontent.com/61421800/205214719-88cc4879-f5f9-4874-85e1-a5a04fe75e44.png)

test the results 
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205214767-b7e49e4d-f217-423a-881f-604a614a1d71.png)

install the package and documentation
```
make install
mkdir -pv           /usr/share/doc/kbd-2.5.1
cp -R -v docs/doc/* /usr/share/doc/kbd-2.5.1
```
![image](https://user-images.githubusercontent.com/61421800/205214813-6b2ee8b2-a734-443a-8bc7-bf41d13e88c0.png)

### Libpipeline-1.5.6
Extract the package
```
tar -xf libpipeline-1.5.6.tar.gz
cd libpipeline-1.5.6
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205215090-7972381c-a37f-4e2f-aa62-fdecdca3e599.png)

test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205215135-0f57a61e-68e0-49d3-bcc7-ef4ce26ad25d.png)

install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205215208-7ad95ef0-2974-4d52-9453-1bb69cadfb24.png)

### Make-4.3
Extract the package
```
tar -xf make-4.3.tar.gz
cd make-4.3.tar.gz
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205215482-50dccb9d-885c-48f4-8590-84d92ed222ca.png)

test the results 
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205215648-b2e95a24-4de6-43c0-a6a0-598607e5f325.png)

install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205215673-9de95d3c-f3d9-4a38-a3e6-5e3a9ba0fbe9.png)

### Patch-2.7.6
Extract the package```
tar -xf patch-2.7.6.tar.xz
cd patch-2.7.6
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205216006-814a6edd-9a16-437a-8bbb-968a5194b8eb.png)

test the results 
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205216086-63fd395d-ddd8-4b81-b844-55bdcfeb3754.png)

install the package
```
make install 
```
![image](https://user-images.githubusercontent.com/61421800/205216126-6de2bb20-94fb-4a6b-9238-7356e454326d.png)

### Tar-1.34
Extract the package
```
tar -xf tar-1.34.tar.xz
cd tar-1.34
```
Prepare the package for compilation, and compile it.
```
FORCE_UNSAFE_CONFIGURE=1  \
./configure --prefix=/usr

make
```
![image](https://user-images.githubusercontent.com/61421800/205216718-3d216069-10c8-49fc-b3b1-ca2519fc0768.png)

test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205217378-581ed062-d2dc-440c-9a6b-7818b3984c14.png)

install the package
```
make install
make -C doc install-html docdir=/usr/share/doc/tar-1.34
```
![image](https://user-images.githubusercontent.com/61421800/205217656-a13e9c2e-67eb-46a2-af1e-4a8dd327491c.png)

### Texinfo-6.8
Extract the package
```
tar -xf texinfo-6.8.tar.xz
cd texinfo-6.8
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```
![image](https://user-images.githubusercontent.com/61421800/205218405-c14f975f-6505-4aed-9e08-e9314ab80531.png)

test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205219138-4130e4c5-9dd2-4c63-9507-dca195f7fde8.png)
![image](https://user-images.githubusercontent.com/61421800/205219158-003bf0b8-f5f9-4171-8782-af3c1f6cb2e6.png)
![image](https://user-images.githubusercontent.com/61421800/205219184-633b50c4-9780-4f2a-a41b-a3b5445d650c.png)
![image](https://user-images.githubusercontent.com/61421800/205219205-9772eddf-5202-4fe9-985b-309070d417f3.png)
![image](https://user-images.githubusercontent.com/61421800/205219229-32e581fd-3601-499a-9766-ad764a6660d9.png)


install the package and components belonging in the TeX installation
```
make install
make TEXMF=/usr/share/texmf install-tex
```
![image](https://user-images.githubusercontent.com/61421800/205219513-5d43e835-5c52-402e-8186-8edb9202d279.png)

To re-create the /usr/share/info/dir file run the following commands
```
pushd /usr/share/info
  rm -v dir
  for f in *
    do install-info $f dir 2>/dev/null
  done
popd
```
![image](https://user-images.githubusercontent.com/61421800/205219607-25362265-8e54-4e62-85f2-bc6d90956f7e.png)

### Vim-9.0.0228
Extract the package
```
tar -xf vim-9.0.0228.tar.gz
cd vim-9.0.0228.tar.gz
```

Change the default location of the vimrc configuration file
```
echo '#define SYS_VIMRC_FILE "/etc/vimrc"' >> src/feature.h
```
![image](https://user-images.githubusercontent.com/61421800/205314521-c6846590-c619-4677-99f8-0ff36a4c066d.png)


Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr
make
```

![image](https://user-images.githubusercontent.com/61421800/205315639-71943c38-7e97-4295-bacc-f6ab5a80fc9b.png)

Run the tests as the tester user, and view the test results
```
chown -Rv tester .
time su tester -c "LANG=en_US.UTF-8 make -j1 test" &> vim-test.log
cat vim-test.log
```
install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205318137-bc91704b-0ccf-438d-98e0-282ef1981839.png)

Create a symlink so that when users enter vi, it will bind to vim. Update another symlink to allow documentation to be accessed via /usr/share/doc/vim-9.0.0228
```
ln -sv vim /usr/bin/vi
for L in  /usr/share/man/{,*/}man1/vim.1; do
    ln -sv vim.1 $(dirname $L)/vi.1
done

ln -sv ../vim/vim90/doc /usr/share/doc/vim-9.0.0228
```
![image](https://user-images.githubusercontent.com/61421800/205318238-2825d7c3-1030-49a5-a9f4-75d0f5dd0c56.png)

Configure vim with default configuration 
```
cat > /etc/vimrc << "EOF"
" Begin /etc/vimrc

" Ensure defaults are set before customizing settings, not after
source $VIMRUNTIME/defaults.vim
let skip_defaults_vim=1

set nocompatible
set backspace=2
set mouse=
syntax on
if (&term == "xterm") || (&term == "putty")
  set background=dark
endif

" End /etc/vimrc
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205318338-ff1fada4-fc2e-415d-93fa-52a013438954.png)

### MarkupSafe-2.1.1
Extract the package

```
tar -xf MarkupSafe-2.1.1.tar.gz
cd MarkupSafe-2.1.1
```
Compile and install the package
```
pip3 wheel -w dist --no-build-isolation --no-deps $PWD
pip3 install --no-index --no-user --find-links dist Markupsafe
```

![image](https://user-images.githubusercontent.com/61421800/205376559-8fd209dc-71d1-4efb-8e18-73f445999a9c.png)

### Jinja2-3.1.2

Extract the package

```
tar -xf Jinja2-3.1.2.tar.gz
cd Jinja2-3.1.2
```
Compile and install the package
```
pip3 wheel -w dist --no-build-isolation --no-deps $PWD
pip3 install --no-index --no-user --find-links dist Jinja2
```
![image](https://user-images.githubusercontent.com/61421800/205377074-96105602-cdef-4165-894c-5690cae3ec47.png)

### Systemd-251

Extract the package
```
tar -xf systemd-251.tar.gz
cd systemd-251
```
Fix a glibc issue and remove two unneeded groups 
```
patch -Np1 -i ../systemd-251-glibc_2.36_fix-1.patch

sed -i -e 's/GROUP="render"/GROUP="video"/' \
       -e 's/GROUP="sgx", //' rules.d/50-udev-default.rules.in
```
![image](https://user-images.githubusercontent.com/61421800/205377462-97e4f288-c22c-475d-8efc-24abf56aca11.png)

Prepare the package for compilation, and compile it. and install the packages and man pages.
```
mkdir -p build
cd       build

meson --prefix=/usr                 \
      --buildtype=release           \
      -Ddefault-dnssec=no           \
      -Dfirstboot=false             \
      -Dinstall-tests=false         \
      -Dldconfig=false              \
      -Dsysusers=false              \
      -Drpmmacrosdir=no             \
      -Dhomed=false                 \
      -Duserdb=false                \
      -Dman=false                   \
      -Dmode=release                \
      -Dpamconfdir=no               \
      -Ddocdir=/usr/share/doc/systemd-251 \
      ..
ninja

ninja install

tar -xf ../../systemd-man-pages-251.tar.xz --strip-components=1 -C /usr/share/man
```
![image](https://user-images.githubusercontent.com/61421800/205379489-c1937579-9c41-46f7-a4f7-99e0e968580b.png)

Create the /etc/machine-id file, setup the basic target structure, and disable a service for upgrading binary distros  
```
systemd-machine-id-setup
systemctl preset-all
systemctl disable systemd-sysupdate
``` 
![image](https://user-images.githubusercontent.com/61421800/205379811-5d0e6be2-7b06-4c4f-be1d-f0e55deaa8e6.png)

### D-Bus-1.14.0

Extract the package
```
tar -xf  dbus-1.14.0.tar.xz
cd dbus-1.14.0
```
Prepare the package for compilation, compile it, and install it.
```
./configure --prefix=/usr                        \
            --sysconfdir=/etc                    \
            --localstatedir=/var                 \
            --runstatedir=/run                   \
            --disable-static                     \
            --disable-doxygen-docs               \
            --disable-xml-docs                   \
            --docdir=/usr/share/doc/dbus-1.14.0 \
            --with-system-socket=/run/dbus/system_bus_socket
make
make install 
```
Create a symlink so d-bus and systemd can use the same machine-id file
```
ln -sfv /etc/machine-id /var/lib/dbus
```
![image](https://user-images.githubusercontent.com/61421800/205380553-c34cc75c-fb68-4b66-92fa-c96f52e84c44.png)

### Man-DB-2.10.2
Extract the package
```
tar -xf  man-db-2.10.2.tar.xz
cd  man-db-2.10.2.tar.xz
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr                         \
            --docdir=/usr/share/doc/man-db-2.10.2 \
            --sysconfdir=/etc                     \
            --disable-setuid                      \
            --enable-cache-owner=bin              \
            --with-browser=/usr/bin/lynx          \
            --with-vgrind=/usr/bin/vgrind         \
            --with-grap=/usr/bin/grap
make
```
![image](https://user-images.githubusercontent.com/61421800/205381139-ca99bd5d-b151-4018-9a92-f349d3816e05.png)

Test the results
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205381289-e8254a20-a309-47eb-99b4-1f6958c18538.png)

Install the package
```
make install
```

![image](https://user-images.githubusercontent.com/61421800/205381348-951c18dd-eb7e-4b44-884a-b9d6547905c9.png)

### Procps-ng-4.0.0
Extract the package
```
tar -xf procps-ng-4.0.0.tar.xz
cd procps-ng-4.0.0
```
Prepare the package for compilation, and compile it.
```
./configure --prefix=/usr                            \
            --docdir=/usr/share/doc/procps-ng-4.0.0 \
            --disable-static                         \
            --disable-kill                           \
            --with-systemd
make
```
![image](https://user-images.githubusercontent.com/61421800/205327922-8004c1ad-8fc9-412b-9f0a-ee317722ba00.png)

Test the results
```
make check
```
![image](https://user-images.githubusercontent.com/61421800/205328426-0a7cda2c-987d-4e36-90ef-ca616be1eed4.png)

Install the package
```
make install
```
![image](https://user-images.githubusercontent.com/61421800/205328525-43d21c18-bb02-4ab9-abce-e8222f0070d5.png)

### Util-linux-2.38.1
Extract the package
```
tar -xf util-linux-2.38.1.tar.xz
cd util-linux-2.38.1
```
Prepare the package for compilation, and compile it.
```
./configure ADJTIME_PATH=/var/lib/hwclock/adjtime   \
            --bindir=/usr/bin    \
            --libdir=/usr/lib    \
            --sbindir=/usr/sbin  \
            --docdir=/usr/share/doc/util-linux-2.38.1 \
            --disable-chfn-chsh  \
            --disable-login      \
            --disable-nologin    \
            --disable-su         \
            --disable-setpriv    \
            --disable-runuser    \
            --disable-pylibmount \
            --disable-static     \
            --without-python
make
```

![image](https://user-images.githubusercontent.com/61421800/205383885-f96a6ef7-8426-4c16-8e05-d066982c6db3.png)

Run the tests as a non-root user. 
```
chown -Rv tester .
su tester -c "make -k check"
```

![image](https://user-images.githubusercontent.com/61421800/205384239-2c866062-4a74-4251-8b5b-884224171081.png)


Install the package
```
make install 
```

![image](https://user-images.githubusercontent.com/61421800/205352309-d3d45085-e910-4037-be6c-633b44bdb874.png)


### E2fsprogs-1.46.5

Extract the e2fsprogs package
```
tar -xf e2fsprogs-1.46.5.tar.gz
cd e2fsprogs-1.46.5.tar.gz
```

Create a build directory 
```
mkdir -v build
cd       build
```
![image](https://user-images.githubusercontent.com/61421800/205355416-d0fea9a2-9785-4401-af31-1455af4efc34.png)


Prepare the package for compilation, and compile it.
```
../configure --prefix=/usr           \
             --sysconfdir=/etc       \
             --enable-elf-shlibs     \
             --disable-libblkid      \
             --disable-libuuid       \
             --disable-uuidd         \
             --disable-fsck
make
```
![image](https://user-images.githubusercontent.com/61421800/205357966-fbccbbb0-3080-425d-8b47-b02b506d377a.png)


Run tests
```
time make check
```
![image](https://user-images.githubusercontent.com/61421800/205385482-7ccd1cf6-4d0b-4104-91e5-e1442c7bbca8.png)

Install the package and remove a static library
```
make install 
rm -fv /usr/lib/{libcom_err,libe2p,libext2fs,libss}.a
``` 
![image](https://user-images.githubusercontent.com/61421800/205385621-a3cc2999-cb65-4774-9608-ea45dd7287e3.png)

Unzip the info file and install additional documentation 
```
gunzip -v /usr/share/info/libext2fs.info.gz
install-info --dir-file=/usr/share/info/dir /usr/share/info/libext2fs.info

makeinfo -o      doc/com_err.info ../lib/et/com_err.texinfo
install -v -m644 doc/com_err.info /usr/share/info
install-info --dir-file=/usr/share/info/dir /usr/share/info/com_err.info
```
![image](https://user-images.githubusercontent.com/61421800/205385682-d4a0767d-607c-4ccd-b29a-10365ddc2c2a.png)


##  Stripping

📜 I was having issues later when I would remove some of these files, so I did not remove them.
### Cleanup 

Cleanup extra files from tests, remove the partially installed compiler from chapter 6 and 7, and remove the tester user 
```
rm -rf /tmp/*
find /usr/lib /usr/libexec -name \*.la -delete
find /usr -depth -name $(uname -m)-lfs-linux-gnu\* | xargs rm -rf
userdel -r tester
```

![image](https://user-images.githubusercontent.com/61421800/205457374-6669f60a-7288-412f-b998-02d82509eeec.png)

## Chapter 9

### General Network Configuration

To use the classic or customized network name run the following to mask the udev's link for the default policy
```
ln -s /dev/null /etc/systemd/network/99-default.link
```

Create a manual naming scheme for the interfaces. Make sure to change the MAC address to be the network device. Run an ifconfig command to see the address.
```
cat > /etc/systemd/network/10-ether0.link << "EOF"
[Match]
# Change the MAC address as appropriate for your network device
MACAddress=00:0C:29:34:73:08

[Link]
Name=ether0
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205459205-6c4899ae-058f-4321-8f12-882f802849bc.png)

```
Create a basic DHCP configuration with the following command for IPv4
```
cat > /etc/systemd/network/10-eth-dhcp.network << "EOF"
[Match]
Name=<network-device-name>

[Network]
DHCP=ipv4

[DHCP]
UseDomains=true
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205459375-256b69d5-ce3c-47e0-8eda-98b8614fd40a.png)

Configure the system hostname. The following will make it so it will be called LFS
```
echo "<lfs>" > /etc/hostname
```
![image](https://user-images.githubusercontent.com/61421800/205459430-8b637470-e02f-4f4e-a09c-ecbe9fc854d3.png)

Create the /etc/hosts file. For this I left it fairly simple
```
cat > /etc/hosts << "EOF"
# Begin /etc/hosts

127.0.0.1 localhost
192.168.0.2 lfs

# End /etc/hosts
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205459603-8565aab8-eb10-48fc-b062-59e517f05940.png)

Create the /etc/adjtime file 
```
cat > /etc/adjtime << "EOF"
0.0 0 0.0
0
LOCAL
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205459937-bfb1a675-ab60-4a73-822b-70cdc077d2bd.png)

Configure the Linux console with the following. This will set font to Lat2-Terminus16
```
cat > /etc/vconsole.conf << "EOF"
FONT=Lat2-Terminus16
EOF
```

Configure the system locale. First get a list of all locales supported by running the following command choose your local and then run
```
locale -a
```
Choose your local name and run the following, make sure to change the local name
```
LC_ALL=en_US.iso88591 locale charmap
```
Then add the local to the bash startup files
```
LC_ALL=en_US.iso88591 locale language
LC_ALL=en_US.iso88591 locale charmap
LC_ALL=en_US.iso88591 locale int_curr_symbol
LC_ALL=en_US.iso88591 locale int_prefix
```
 
![image](https://user-images.githubusercontent.com/61421800/205460955-62aa17af-d286-4afa-9f2c-3e8d1f166a30.png)

Then create the /etc/locale.conf file
```
cat > /etc/locale.conf << "EOF"
LANG=en_US.ISO-8859-1
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205461110-ded2a9fc-309e-4284-b8a3-bc1ac2269069.png)

Creating the /etc/inputrc file
```
cat > /etc/inputrc << "EOF"
# Begin /etc/inputrc
# Modified by Chris Lynn <roryo@roryo.dynup.net>

# Allow the command prompt to wrap to the next line
set horizontal-scroll-mode Off

# Enable 8-bit input
set meta-flag On
set input-meta On

# Turns off 8th bit stripping
set convert-meta Off

# Keep the 8th bit for display
set output-meta On

# none, visible or audible
set bell-style none

# All of the following map the escape sequence of the value
# contained in the 1st argument to the readline specific functions
"\eOd": backward-word
"\eOc": forward-word

# for linux console
"\e[1~": beginning-of-line
"\e[4~": end-of-line
"\e[5~": beginning-of-history
"\e[6~": end-of-history
"\e[3~": delete-char
"\e[2~": quoted-insert

# for xterm
"\eOH": beginning-of-line
"\eOF": end-of-line

# for Konsole
"\e[H": beginning-of-line
"\e[F": end-of-line

# End /etc/inputrc
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205461153-a6e581c3-e601-46c5-8cd1-ae1343acac7e.png)

Create the /etc/shells file with the following 
```
cat > /etc/shells << "EOF"
# Begin /etc/shells

/bin/sh
/bin/bash

# End /etc/shells
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205461181-7d5561d6-f2a4-4f18-806d-414e73d968c4.png)

To disable screen clearing at boot time run the following 
```
mkdir -pv /etc/systemd/system/getty@tty1.service.d

cat > /etc/systemd/system/getty@tty1.service.d/noclear.conf << EOF
[Service]
TTYVTDisallocate=no
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205461283-9cafbe6e-a262-4ea3-9699-3a9af9f72363.png)
Run the following to disable /tmp created as a tmpfs 
```
ln -sfv /dev/null /etc/systemd/system/tmp.mount
```
![image](https://user-images.githubusercontent.com/61421800/205461324-e5bf61dc-d4f4-432a-82fa-3c470d1fb78e.png)

Core dumps can be helpful for debugging crashed programs, make it so that core dumps can only use a maximum of 5G
```
mkdir -pv /etc/systemd/coredump.conf.d

cat > /etc/systemd/coredump.conf.d/maxuse.conf << EOF
[Coredump]
MaxUse=5G
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205461475-d002d858-e56d-4027-80d7-530ffb99acff.png)

## Chapter 10

Create the /etc/ftab file. Make sure to change the `<xxx>`, `<yyy>`, and `<fff>` 
```
cat > /etc/fstab << "EOF"
# Begin /etc/fstab

# file system  mount-point  type     options             dump  fsck
#                                                              order

/dev/<xxx>     /            <fff>    defaults            1     1
/dev/<yyy>     swap         swap     pri=1               0     0

# End /etc/fstab
EOF
```
The following is what my /etc/fstab file is 
```
cat > /etc/fstab << "EOF"
# Begin /etc/fstab

# file system  mount-point  type     options             dump  fsck
#                                                              order

/dev/sdb3     /            ext4    defaults            1     1
/dev/sdb4     /home            ext4    defaults            1     1
/dev/sdb5    swap         swap     pri=1               0     0

# End /etc/fstab
EOF
```

![image](https://user-images.githubusercontent.com/61421800/205461755-5a5b9bea-82a6-4e1e-afd6-d36c49b1c8f7.png)

Install the kernel. This can take 1.5 - 130.0 SBU (typically about 12 SBU) 

```
cd /sources/
tar -xf  linux-5.19.2.tar.xz 
cd  linux-5.19.2.tar.xz 

time make mrproper
```
⏸️ snapshot taken here

Then go into the menu
```
make menuconfig
```

![image](https://user-images.githubusercontent.com/61421800/205463164-655ac8ee-5b6d-4354-8ee0-90150fa49230.png)

![image](https://user-images.githubusercontent.com/61421800/205463329-1a1d6d54-93ae-4321-b234-2de51c651bf7.png)

![image](https://user-images.githubusercontent.com/61421800/205464217-97e5d6d9-da66-4aa7-b926-e1d05d645386.png)


![image](https://user-images.githubusercontent.com/61421800/205463316-e1fb2b07-95ad-4aa6-a3f5-d565b36e20a2.png)

![image](https://user-images.githubusercontent.com/61421800/205464281-2dd6c7f5-1263-4f2c-90f4-127d01b53a65.png)


![image](https://user-images.githubusercontent.com/61421800/205463391-6a8d0d19-e6dd-4370-b75f-f56a97bc05db.png)
![image](https://user-images.githubusercontent.com/61421800/205463402-d04fae65-aa4f-4d2b-9ebf-5157e5370652.png)
![image](https://user-images.githubusercontent.com/61421800/205463414-57a10272-f01f-4246-aa06-93d041aad987.png)
![image](https://user-images.githubusercontent.com/61421800/205463430-f6f272c4-1a65-4e15-a88d-48cf6f6df3cd.png)
![image](https://user-images.githubusercontent.com/61421800/205463493-b138ad29-0423-456f-b887-90b556d0a5ff.png)
![image](https://user-images.githubusercontent.com/61421800/205463521-b97b0c41-7ee7-4377-8db6-109f19cc0a49.png)
![image](https://user-images.githubusercontent.com/61421800/205463534-61c5ad1a-5187-4e9b-b7a4-05285c7248ee.png)
![image](https://user-images.githubusercontent.com/61421800/205463546-e6fc3dff-9bcf-418a-9989-2e1e0b036d33.png)
![image](https://user-images.githubusercontent.com/61421800/205463559-e937cd97-6b38-488f-bd9e-de18c0fc19bb.png)
![image](https://user-images.githubusercontent.com/61421800/205463625-c6c39fb4-a4c4-45a7-aeef-dc80b4335000.png)
![image](https://user-images.githubusercontent.com/61421800/205463647-0df094b4-f194-4adc-b707-128636c7b4cd.png)
![image](https://user-images.githubusercontent.com/61421800/205463659-4a260c98-48ef-4a29-bbfe-f4350ba7e750.png)
![image](https://user-images.githubusercontent.com/61421800/205463675-43370eb6-fb00-4419-9b20-9e0d527ba1c6.png)
![image](https://user-images.githubusercontent.com/61421800/205463683-0f2d3e21-852e-4351-8b0c-1776fe9ea56a.png)
![image](https://user-images.githubusercontent.com/61421800/205463699-72b20d59-272f-49dc-921a-65db41815f84.png)
![image](https://user-images.githubusercontent.com/61421800/205463763-2213a9dc-43eb-4259-b15e-c5b133c42c9e.png)
![image](https://user-images.githubusercontent.com/61421800/205463775-ec8753a4-46ef-40a4-be45-6acd12faeaae.png)
![image](https://user-images.githubusercontent.com/61421800/205463789-c9c6384e-66fd-49db-a38f-84f93328e428.png)
![image](https://user-images.githubusercontent.com/61421800/205463800-07b777ab-85f2-410e-a05d-f9f4f49a0a06.png)
![image](https://user-images.githubusercontent.com/61421800/205463822-4183a39a-5e93-4dc4-b928-2befd95a3176.png)
![image](https://user-images.githubusercontent.com/61421800/205463825-47b85f29-56e2-4409-a920-0d526b043968.png)
![image](https://user-images.githubusercontent.com/61421800/205463842-f8a8a8a3-e50d-4688-b447-dd9f7a0e8949.png)
![image](https://user-images.githubusercontent.com/61421800/205463852-ac0051cb-a91a-4eab-b2c8-53aa2ecd078f.png)
![image](https://user-images.githubusercontent.com/61421800/205463859-b88d904d-7b34-4d32-b0c0-e3dd064c3e09.png)

Make sure to enable some additional features for 64-bit systems 

![image](https://user-images.githubusercontent.com/61421800/205463893-d1ae71ec-ba6e-4c78-ba76-d251f9b34179.png)

![image](https://user-images.githubusercontent.com/61421800/205463887-b1475fea-1b14-4f17-b462-f6153ba99747.png)

![image](https://user-images.githubusercontent.com/61421800/205463901-064ebc43-496c-45ec-8b3d-cb86f03dc129.png)

![image](https://user-images.githubusercontent.com/61421800/205463947-44bf2ea0-9b9e-405e-b82a-6f54c777f182.png)

![image](https://user-images.githubusercontent.com/61421800/205463959-89054a94-5aca-44e8-add8-4fcb1a89f4f6.png)

![image](https://user-images.githubusercontent.com/61421800/205463969-d3e46b63-7b00-4d22-a4ff-283520fb4c3f.png)

![image](https://user-images.githubusercontent.com/61421800/205463996-ce6c69ec-ab17-4053-b2f9-174739bf3fc1.png)

![image](https://user-images.githubusercontent.com/61421800/205464038-a208fd08-67b5-4703-acd9-e2b7cfb829e2.png)

![image](https://user-images.githubusercontent.com/61421800/205464046-f95442a2-b055-4e6d-87e1-ae3eb8ea1f4c.png)


A couple other things I tried since I'm running this on vmware.
![image](https://user-images.githubusercontent.com/61421800/205963356-9dff5ed0-a930-4af1-bb58-7f8e0a06dc96.png)

![image](https://user-images.githubusercontent.com/61421800/205965879-231317a5-a6a4-4eeb-b7c6-0176949095b0.png)

click save then enter a backup filename to be saved

![image](https://user-images.githubusercontent.com/61421800/205464090-4a27059d-35d8-49f6-a045-ecc07b8e0f79.png)

Then press escape until you see this screen and select yes
![image](https://user-images.githubusercontent.com/61421800/205464683-55cc6624-f388-4b97-a30d-686bf0c7c465.png)

Compile the kernel image and modules
```
time make 
```

![image](https://user-images.githubusercontent.com/61421800/205467212-ee96189e-1d2b-4d8b-9945-2140a7a219a5.png)

Then install the modules
```
make modules_install
```
![image](https://user-images.githubusercontent.com/61421800/205467237-4f7b0882-49db-43b7-9228-7bb77f9ff9c1.png)


mount the /boot partition in the chroot environment 
```
mount /dev/sdb2 /boot
```
Some additional steps are needed to complete installation. 
```
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-5.19.2-lfs-11.2-systemd
cp -iv System.map /boot/System.map-5.19.2
cp -iv .config /boot/config-5.19.2
```

Install the documentation for the linux kernel 
```
install -d /usr/share/doc/linux-5.19.2
cp -r Documentation/* /usr/share/doc/linux-5.19.2
```
![image](https://user-images.githubusercontent.com/61421800/205467406-d4617354-2e4a-420c-8fa1-c3ffe8da2600.png)

### Configuring linux module load order
Create a new /etc/modprobe.d/usb.conf  file 
```
install -v -m755 -d /etc/modprobe.d
cat > /etc/modprobe.d/usb.conf << "EOF"
# Begin /etc/modprobe.d/usb.conf

install ohci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i ohci_hcd ; true
install uhci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i uhci_hcd ; true

# End /etc/modprobe.d/usb.conf
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205467432-406057c6-1151-444f-b7fd-6bb1a27659ec.png)

Either take a snapshot or run the following command to create an emergency boot disk 
```
cd /tmp
grub-mkrescue --output=grub-img.iso
xorriso -as cdrecord -v dev=/dev/cdrw blank=as_needed grub-img.iso
```

Install grub with the following
```
grub-install /dev/sda
```
![image](https://user-images.githubusercontent.com/61421800/205467594-ab0baac2-9bcd-4c88-8db6-be10a3d3381f.png)

Generate the GRUB configuration file
```
cat > /boot/grub/grub.cfg << "EOF"
# Begin /boot/grub/grub.cfg
set default=0
set timeout=5

insmod ext2
set root=(hd1,2)

menuentry "GNU/Linux, Linux 5.19.2-lfs-11.2-systemd" {
        linux  /vmlinuz-5.19.2-lfs-11.2-systemd root=/dev/sdb3 ro
}
EOF
```
![image](https://user-images.githubusercontent.com/61421800/205467777-66d69b6a-6019-48f8-a8be-f5d5000c6598.png)

## Chapter 11

At this point the entire LFS system should be made. Create a file to tell what LFS version was created
```
echo 11.2-systemd > /etc/lfs-release

cat > /etc/lsb-release << "EOF"
DISTRIB_ID="Linux From Scratch"
DISTRIB_RELEASE="11.2-systemd"
DISTRIB_CODENAME="Emily Crawford"
DISTRIB_DESCRIPTION="Linux From Scratch"
EOF

cat > /etc/os-release << "EOF"
NAME="Linux From Scratch"
VERSION="11.2-systemd"
ID=lfs
PRETTY_NAME="Linux From Scratch 11.2-systemd"
VERSION_CODENAME="Emily Crawford"
EOF
```

![image](https://user-images.githubusercontent.com/61421800/205467852-ad9780f3-cbfc-433d-a578-14a2f62d64ab.png)

### Reboot the system! 

First logout of the chroot environment, unmount the virtual systems and partitions, and finally the entire LFS system 
```
logout 

umount -v $LFS/dev/pts
umount -v $LFS/dev
umount -v $LFS/run
umount -v $LFS/proc
umount -v $LFS/sys
umount -v $LFS/home

cd ../.. 
umount -v $LFS
```
![image](https://user-images.githubusercontent.com/61421800/205468138-1a65449a-b474-47c1-bebf-c00933d99af4.png)

Finally shutdown the system 
```
shutdown -r now
```

## Post reboot 

After the system has rebooted it should go to a GRUB screen 

Then if there are no errors it should go to the boot screen and have a prompt to login.  

![image](https://user-images.githubusercontent.com/61421800/206084756-25967869-7dc4-4b94-8d81-7c3950daf7fd.png)

The hostname should be lfs and the user should be root 

![image](https://user-images.githubusercontent.com/61421800/206094090-7d1a1499-06a9-4269-92a0-5991bd065239.png)

Configure the networking, first run an `ip a` command to get the device name and edit the file in `/etc/systemd/network/10-eth-dhcp.network`

![image](https://user-images.githubusercontent.com/61421800/206085611-4456d9b6-3e84-4765-b5a7-8dea228b313c.png)


Then restart the network
```
systemctl restart systemd-networkd
```
In my case there was a failure with networkd

![egg](https://user-images.githubusercontent.com/61421800/206092989-589a5b91-ed00-4351-8eb0-2627ede1ac12.jpg)

To fix it I added the `system-network` user which was referenced in the `/usr/lib/systemd/system/system-networkd.service`

![image](https://user-images.githubusercontent.com/61421800/206093252-dde27980-16f2-4bc0-8034-2a057baf05be.png)

![image](https://user-images.githubusercontent.com/61421800/206093381-3504e83c-dc8b-4e8d-999d-1352c5134f1f.png)

Then checking the ip address again will show it changed 

![image](https://user-images.githubusercontent.com/61421800/206093800-d3e4a8c1-02c6-458b-82ef-add69ee071f8.png)

The machine has internet access as well

![image](https://user-images.githubusercontent.com/61421800/206093866-46f60ded-1aee-4c16-a70b-0d10daba006c.png)


## Errors encountered and what they mean 

![image](https://user-images.githubusercontent.com/61421800/205469712-01c104aa-4bfa-43d4-8bae-8b3f6a3f0052.png)

This means the specified hard disk was wrong, go back to the grub file and select it to the correct one. 


![image](https://user-images.githubusercontent.com/61421800/205764309-8e3e2d35-e88a-47a6-9aae-6ac8ea15f146.png)

This means it couldn't find the specified kernel file, again this could mean the grub file is wrong and needs to be corrected. 


![image](https://user-images.githubusercontent.com/61421800/205797377-7afb0e9e-1096-4f5a-8c55-54f316100cae.png)

This means it couldn't find a working init file/kernel config is wrong. The kernel config could be wrong, vmware might not be mounting the disks correctly. 

To conclude it seemed there were errors with the fstab, the config file and the grub file. After everything was fixed, I was able to boot 🎊. 
