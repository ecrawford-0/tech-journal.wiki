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

