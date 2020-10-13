# About
This guide describes the procedure currently recommended for
preparing a Debian (or most Debain-based) GNU/Linux system
for building captdriver 0.1.x.

## Tested Systems
This guide has been verified to work on Debian 10 "buster"
(10.3, 10.6), Ubuntu 19.10 and Xubuntu 18.04.1.

It is expected to work on most other Debian or Ubuntu-based
operating systems that base their packages on Debian's, use
the same names, and the Advanced Package Tool (`apt`) to 
distribute and manage software packages.

# Build Prerequisites
The software needed to build captdriver is in the following
packages or package groups:

* `build-essential` (package group)

* `automake`

* `libcups2-dev`

Git is found in the `git` package, and is optional.

As the superuser, install the important packages:
```
apt install build-essential automake libcups2-dev
```

Once you have completed this stage, return to the [unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide#building-and-installation),
and pick the right Stage 2 guide to compile the driver.

# References
Advanced Package Tool. Debian Wiki. https://wiki.debian.org/Apt