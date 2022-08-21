# Foreword
The process of building captdriver varies between operating
systems. This guide attempts to describe the process of
building and installing captdriver on your system, while
taking into account the different operating systems you may
be running.

The entire process of building captdriver from source and
installing it can be broken down into four stages:

1. Preparing the build environment on your system.

2. Downloading and compiling the source code.

3. Copying captdriver to the CUPS filter directory.

4. Configuring the printer for use with the CUPS daemon.

# Building and Installation
The table below highlights the similarities and differences
between operating systems when building and installing
captdriver. To use it, identify your operating system
(OS distribution) and then follow the guides in order, from
1 to 4.

OS/Distro | 1: Build Env. Preparation | 2. Download & Compile | 3. Installation | 4. Configuration
----------|---------------------------|-----------------------|-----------------|-----------------
CentOS (8.1.1911) | [Fedora BE][fed-be] | [Build guide][gnu-build] | [GNU/Linux install][gnulin-install] | [Command line][config-cmd] |
Debian | [Debian BE][deb-be] | [Build guide][gnu-build] | [GNU/Linux install][gnulin-install] | [Command line][config-cmd] |
Fedora (22+) | [Fedora BE][fed-be] | [Build guide][gnu-build] | [GNU/Linux install][gnulin-install] | [Command line][config-cmd] |
Xubuntu | [Debian BE][deb-be] | [Build guide][gnu-build] | [GNU/Linux install][gnulin-install] | [Command line][config-cmd] | 
Zorin OS | [Debian BE][deb-be] | [Build guide][gnu-build] | [GNU/Linux install][gnulin-install] | [Command line][config-cmd] | 


[config-cmd]: https://github.com/mounaiban/captdriver/wiki/Configuring-captdriver-from-the-Command-Line "Configuring captdriver from the Command Line"
[deb-be]: https://github.com/mounaiban/captdriver/wiki/Preparing-the-Build-Environment-on-Debian "Preparing the Build Environment on Debian"
[fed-be]: https://github.com/mounaiban/captdriver/wiki/Preparing-the-Build-Environment-on-Fedora "Preparing the Build Environment on Fedora"
[gnulin-install]: https://github.com/mounaiban/captdriver/wiki/Installing-captdriver-on-GNU-Linux
[gnu-build]: https://github.com/mounaiban/captdriver/wiki/Getting-and-compiling-captdriver

# Acknowledgement
This guide contains information adapted from the Candid's Brain [LBP2900 Printer on Linux](https://brain.cdauth.eu/2014/01/16/canon-lbp2900-printer-on-linux/) tutorial, first published 2014 January 16th.