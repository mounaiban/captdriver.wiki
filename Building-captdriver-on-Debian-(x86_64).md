This guide was verified to work with Debian 10.3 "buster",
Ubuntu Desktop 19.10, and Xubuntu 18.04.1.

# About
This guide describes the procedure currently followed to
compile captdriver on Debian systems. These procedures were
found to also work on Ubuntu.

# Prerequisites
The following packages were installed using `apt` to enable
successful compilation of captdriver:

* All members of `build-essential`
* `automake`
* `libcups2-dev`

As usual, `git` is optional but highly recommended for those
who wish to contribute.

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
