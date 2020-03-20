# About
This guide describes the procedure currently followed to
compile captdriver on Fedora. This procedure has been
tested on the following systems:

* CentOS Linux 8.1.1911

* Fedora 31 LXDE

* Fedora 32 Workstation Beta

# Prerequisites
The following packages were installed using `dnf` to enable
successful compilation of captdriver:

* All members of `@"Development Tools"`
* `automake`
* `autoconf`
* `cups-devel`

`git` is part of the `@"Development Tools"` group and will be installed.

## Alternate Package Names
* On Fedora, `@"Developent Tools"` is also known as `@development-tools`

# Procedure

## Downloading the source tree
If you are using Git, clone the source tree to your local 
file system:
```
git clone https://github.com/mounaiban/captdriver.git
```
Otherwise, just grab the ZIP file and extract it to a
directory of your choice.

## Compiling captdriver
The following commands were executed in the same directory
as the cloned Git repository or extracted ZIP file (source root)
*in sequence*:

```
# Create the configure script
aclocal
autoconf
automake --add-missing
# Build the driver and install (the CMMI routine)
./configure
make
sudo make install
```
