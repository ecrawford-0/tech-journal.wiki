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
```
![image](https://user-images.githubusercontent.com/61421800/204410713-3f4715c0-a44f-4740-a299-2e539c219e8d.png)

### Bzip2-1.0.8
