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

Below is the contents of the wget-list-systemd file

```                                           
https://download.savannah.gnu.org/releases/acl/acl-2.3.1.tar.xz
https://download.savannah.gnu.org/releases/attr/attr-2.5.1.tar.gz
https://ftp.gnu.org/gnu/autoconf/autoconf-2.71.tar.xz
https://ftp.gnu.org/gnu/automake/automake-1.16.5.tar.xz
https://ftp.gnu.org/gnu/bash/bash-5.1.16.tar.gz
https://github.com/gavinhoward/bc/releases/download/6.0.1/bc-6.0.1.tar.xz
https://ftp.gnu.org/gnu/binutils/binutils-2.39.tar.xz
https://ftp.gnu.org/gnu/bison/bison-3.8.2.tar.xz
https://www.sourceware.org/pub/bzip2/bzip2-1.0.8.tar.gz
https://github.com/libcheck/check/releases/download/0.15.2/check-0.15.2.tar.gz
https://ftp.gnu.org/gnu/coreutils/coreutils-9.1.tar.xz
https://dbus.freedesktop.org/releases/dbus/dbus-1.14.0.tar.xz
https://ftp.gnu.org/gnu/dejagnu/dejagnu-1.6.3.tar.gz
https://ftp.gnu.org/gnu/diffutils/diffutils-3.8.tar.xz
https://downloads.sourceforge.net/project/e2fsprogs/e2fsprogs/v1.46.5/e2fsprogs-1.46.5.tar.gz
https://sourceware.org/ftp/elfutils/0.187/elfutils-0.187.tar.bz2
https://sourceforge.net/projects/expat/files/expat/2.5.0/expat-2.5.0.tar.xz
https://prdownloads.sourceforge.net/expect/expect5.45.4.tar.gz
https://astron.com/pub/file/file-5.42.tar.gz
https://ftp.gnu.org/gnu/findutils/findutils-4.9.0.tar.xz
https://github.com/westes/flex/releases/download/v2.6.4/flex-2.6.4.tar.gz
https://ftp.gnu.org/gnu/gawk/gawk-5.1.1.tar.xz
https://ftp.gnu.org/gnu/gcc/gcc-12.2.0/gcc-12.2.0.tar.xz
https://ftp.gnu.org/gnu/gdbm/gdbm-1.23.tar.gz
https://ftp.gnu.org/gnu/gettext/gettext-0.21.tar.xz
https://ftp.gnu.org/gnu/glibc/glibc-2.36.tar.xz
https://ftp.gnu.org/gnu/gmp/gmp-6.2.1.tar.xz
https://ftp.gnu.org/gnu/gperf/gperf-3.1.tar.gz
https://ftp.gnu.org/gnu/grep/grep-3.7.tar.xz
https://ftp.gnu.org/gnu/groff/groff-1.22.4.tar.gz
https://ftp.gnu.org/gnu/grub/grub-2.06.tar.xz
https://ftp.gnu.org/gnu/gzip/gzip-1.12.tar.xz
https://github.com/Mic92/iana-etc/releases/download/20220812/iana-etc-20220812.tar.gz
https://ftp.gnu.org/gnu/inetutils/inetutils-2.3.tar.xz
https://launchpad.net/intltool/trunk/0.51.0/+download/intltool-0.51.0.tar.gz
https://www.kernel.org/pub/linux/utils/net/iproute2/iproute2-5.19.0.tar.xz
https://files.pythonhosted.org/packages/source/J/Jinja2/Jinja2-3.1.2.tar.gz
https://www.kernel.org/pub/linux/utils/kbd/kbd-2.5.1.tar.xz
https://www.kernel.org/pub/linux/utils/kernel/kmod/kmod-30.tar.xz
https://www.greenwoodsoftware.com/less/less-590.tar.gz
https://www.kernel.org/pub/linux/libs/security/linux-privs/libcap2/libcap-2.65.tar.xz
https://github.com/libffi/libffi/releases/download/v3.4.2/libffi-3.4.2.tar.gz
https://download.savannah.gnu.org/releases/libpipeline/libpipeline-1.5.6.tar.gz
https://ftp.gnu.org/gnu/libtool/libtool-2.4.7.tar.xz
https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.19.2.tar.xz
https://ftp.gnu.org/gnu/m4/m4-1.4.19.tar.xz
https://ftp.gnu.org/gnu/make/make-4.3.tar.gz
https://download.savannah.gnu.org/releases/man-db/man-db-2.10.2.tar.xz
https://www.kernel.org/pub/linux/docs/man-pages/man-pages-5.13.tar.xz
https://files.pythonhosted.org/packages/source/M/MarkupSafe/MarkupSafe-2.1.1.tar.gz
https://github.com/mesonbuild/meson/releases/download/0.63.1/meson-0.63.1.tar.gz
https://ftp.gnu.org/gnu/mpc/mpc-1.2.1.tar.gz
https://ftp.gnu.org/gnu/mpfr/mpfr-4.1.0.tar.xz
https://invisible-mirror.net/archives/ncurses/ncurses-6.3.tar.gz
https://github.com/ninja-build/ninja/archive/v1.11.0/ninja-1.11.0.tar.gz
https://www.openssl.org/source/openssl-3.0.5.tar.gz
https://ftp.gnu.org/gnu/patch/patch-2.7.6.tar.xz
https://www.cpan.org/src/5.0/perl-5.36.0.tar.xz
https://pkg-config.freedesktop.org/releases/pkg-config-0.29.2.tar.gz
https://sourceforge.net/projects/procps-ng/files/Production/procps-ng-4.0.0.tar.xz
https://sourceforge.net/projects/psmisc/files/psmisc/psmisc-23.5.tar.xz
https://www.python.org/ftp/python/3.10.7/Python-3.10.7.tar.xz
https://www.python.org/ftp/python/doc/3.10.7/python-3.10.7-docs-html.tar.bz2
https://ftp.gnu.org/gnu/readline/readline-8.1.2.tar.gz
https://ftp.gnu.org/gnu/sed/sed-4.8.tar.xz
https://github.com/shadow-maint/shadow/releases/download/4.12.2/shadow-4.12.2.tar.xz
https://github.com/systemd/systemd/archive/v251/systemd-251.tar.gz
https://anduin.linuxfromscratch.org/LFS/systemd-man-pages-251.tar.xz
https://ftp.gnu.org/gnu/tar/tar-1.34.tar.xz
https://downloads.sourceforge.net/tcl/tcl8.6.12-src.tar.gz
https://downloads.sourceforge.net/tcl/tcl8.6.12-html.tar.gz
https://ftp.gnu.org/gnu/texinfo/texinfo-6.8.tar.xz
https://www.iana.org/time-zones/repository/releases/tzdata2022c.tar.gz
https://www.kernel.org/pub/linux/utils/util-linux/v2.38/util-linux-2.38.1.tar.xz
https://anduin.linuxfromscratch.org/LFS/vim-9.0.0228.tar.gz
https://anduin.linuxfromscratch.org/LFS/wheel-0.37.1.tar.gz
https://cpan.metacpan.org/authors/id/T/TO/TODDR/XML-Parser-2.46.tar.gz
https://tukaani.org/xz/xz-5.2.6.tar.xz
https://zlib.net/zlib-1.2.12.tar.xz
https://github.com/facebook/zstd/releases/download/v1.5.2/zstd-1.5.2.tar.gz
https://www.linuxfromscratch.org/patches/lfs/11.2/bzip2-1.0.8-install_docs-1.patch
https://www.linuxfromscratch.org/patches/lfs/11.2/coreutils-9.1-i18n-1.patch
https://www.linuxfromscratch.org/patches/lfs/11.2/glibc-2.36-fhs-1.patch
https://www.linuxfromscratch.org/patches/lfs/11.2/kbd-2.5.1-backspace-1.patch
https://www.linuxfromscratch.org/patches/lfs/11.2/systemd-251-glibc_2.36_fix-1.patch
https://www.linuxfromscratch.org/patches/lfs/11.2/zstd-1.5.2-upstream_fixes-1.patch
```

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

Finally all the files downloaded md5 was checked. However because python, zlib and expat changed the mda checksum file was updated to reflect these changes. 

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


## Chapter 5