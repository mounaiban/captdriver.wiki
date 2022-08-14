# Prerequisites
If you have not completed **Stage 2, Downloading and compiling
captdriver, which prepares ready-to-use driver binaries and printer
description files**, please complete that stage before proceeding.
You should be able to find a suitable guide to do this with the
[unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide#building-and-installation).

A successful build or compilation is indicated by all of the following:

* No error messages.

  * Getting `Nothing to be done` and `Leaving directory`
    messages at the end of the build process may be taken as
    indications of success.

* The presence of a binary named `rastertocapt` in the `src/`
  subdirectory of the source code directory (source tree).

* A `ppd/` subdirectory in the source tree's root directory
  containing the PPD files.

# Installation
As the superuser, run this command inside the source tree's
root directory:
```
make install
```
This process copies the `rastertocapt` binary into the
`/usr/local/bin` directory. This binary will be owned by
the superuser, and will have read-and-execute-only access
to all other users (and applications masquerading as users).

Copy the `rastertocapt` to the CUPS `filter/` directory to install
the driver:

```
cp -p /usr/local/bin/rastertocapt $(cups-config --serverbin)/filter/
```

Leave the `.ppd` files for now, as they will only be used in Stage 4 of
the installation, CUPS daemon configuration. Return to the 
[unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide#building-and-installation) and pick the right guide for your
operating system.

# Notes
The `$(cups-config --serverbin)` command expands to the full (absolute) 
path to the CUPS directory. Although `/usr/lib/cups/` seems to be a popular
choice by a wide margin, this command is used, just in case the location of
the CUPS directory is different from expected.

For security reasons, CUPS will only run filters that are owned by the root
user with read-and-execute-only permissions to all other users. 

# References
File Permissions. Filter and Backend Programming. CUPS Documentation. https://www.cups.org/doc/api-filter.html#PERMISSIONS Accessed 2020-04-15

[Captdriver Issue #7](https://github.com/agalakhov/captdriver/issues/7#issuecomment-604221791)