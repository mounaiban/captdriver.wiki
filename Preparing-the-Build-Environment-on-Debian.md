# About
This guide describes the procedure currently recommended for
preparing a Debian (or most Debain-based) GNU/Linux system
for building captdriver 0.1.x.

## Tested Systems
This guide has been verified to work on Debian 10.3 "buster",
Ubuntu 19.10 and Xubuntu 18.04.1.

It is expected to work on most other Debian or Ubuntu-based
operating systems that base their packages on Debian's, use
the same names, and the Advanced Package Tool (`apt`) to 
distribute and manage software packages.

# Build Prerequisites
The software needed to build captdriver is in the following
packages or package groups:

* `build-essential` (package group)

* `automake`

* `libcups2-devel`

Git is found in the `git` package, and is optional.

# References
Advanced Package Tool. Debian Wiki. https://wiki.debian.org/Apt