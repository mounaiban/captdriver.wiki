# About
Captdriver is a free and open-source driver for Canon 
printers that only accept the proprietary Canon Advanced
Printing Technology (CAPT) data stream format and communications
protocol. This includes many, but not all Canon laser printers
with an LBP- model number. [Some Canon lasers 
from the imageCLASS and imageRUNNER series have been reported to use 
CAPT as well][ibm].

In CUPS terminology, [captdriver is a *filter*][cups-raster-driver]
which converts data to be printed into the CAPT format. 

Captdriver will only aim to support printers that only support CAPT.
Support for Canon printers that accept open standards such as Printer
Control Language (PCL) and PostScript are beyond the scope of this project,
as CUPS has comprehensive built-in support for these devices.

This project is based on the works of Rildo Pragana, Nicholas Boichat, 
Alexey Galakhov, Benoit Bolsee as well as Vitaliy Tomin.

## Status
[Alexey Galakhov](https://github.com/agalakhov) has pretty 
much nailed it with the data stream format and communications
protocol, and the driver performs well in essential printing
tasks on the admittedly small number of supported printers.
Extra features such as toner saving modes and ink monitors are
yet to be implemented.

At this stage contributions from the wider community is pretty
much necessary to make any further progress with captdriver's
compatibility, particularly with expanding the range of
supported devices.

The driver currently only recognises three out of the many
[[targeted printers|CAPT only Canon Printers]]. Help with
widening support, adding missing features and improving 
reliability is wanted, and would be greatly appreciated

End users who use any supported printer are also welcome 
to try the driver, under the condition that users will
be using this software _at their own risk_. This software
is licensed under the terms and conditions of the [GNU
General Public License, Version 3](https://www.gnu.org/licenses/gpl-3.0.html).

### Device Support
The following printers are currently recognised by the driver:
* LBP2900
* [[LBP3000|LBP3000 Support]]
* LBP3010

Of the above printers, the LBP2900 and LBP3000 have been reported 
to work consistently.

## A Note About This Fork
This repository is largely a curated version of [Alexey Galakhov's 
repository](https://github.com/agalakhov/captdriver). However,
differences in the codebases may be encountered, usually as a
result of programming studies and experiments. Only changes verified
to be beneficial will be submitted to Galakhov's repository via
pull requests. For the cleanest code, cloning from Galakhov's 
repository is recommended. 

# Building and Installing Captdriver
To build captdriver from source and install it on your system,
determine your operating system (a GNU/Linux distribution counts
as a distinct operating system in this wiki) and your desktop
environment (the software that supports your graphical user 
interface) if you are using one. Select the right guides for your
operating system, then follow the the instructions in the guides
in this order:

1. Build Guide
2. Installation Guide
3. Configuration Guide

Here are some examples on choosing guides for some major operating
systems:


* CentOS: Building on Fedora, Installing on GNU/Linux,
  Configuring on GNOME
* Debian with XFCE: Building on Debian, Installing on GNU/Linux,
  Configuring on XFCE
* Fedora Workstation: Building on Fedora, Installing on GNU/Linux,
  Configuring on GNOME
* Ubuntu Desktop 19.10: Building on Debian, Installing on GNU/Linux,
  Configuring on GNOME

Guides for building and installation are kept on separate pages
due to the insurmountable number of possible configurations between:

* Package managers used to download and install dependencies,
* Package names used by repositories to identify the same 
  dependencies
* Desktop environments

# Motivations
At time of writing, the only supported way to use CAPT-only
printers is to install proprietary drivers from Canon.
While support is reliable in Windows and macOS (with a
few minor annoyances), the process of setting up the
proprietary CUPS driver and getting it to work on other 
operating systems^, especially GNU/Linux, was found to be 
frustrating.

This project aims to produce a free and open-source 
alternative to the proprietary drivers that can be maintained
by the general public. It is hoped that through contributions
from the greater community, a reliable and trouble-free experience
can be finally achieved when using these printers with alternative 
operating systems.

> ^ macOS (nee OS X, nee Mac OS X) uses CUPS to enable printing,
> and is assumed to be the only operating system to date that has 
> consistently provided reliable support for CAPT-only printers
> via CUPS using the proprietary drivers.

# Further Reading
Details of the CAPT format, including printer control
protocols, status registers and compression algorithms are
documented in the `SPECS` file. While incomplete and expected to
contain errors and omissions, help with expanding it and making
corrections is greatly appreciated.

[ibm]: https://www-01.ibm.com/support/docview.wss?uid=nas8N1019527
"IBM. IBM Information on Printers by Canon. IBM Support. 
Reference #N1019527. Updated 2017-03-28."

[cups-raster-driver]: https://www.cups.org/doc/raster-driver.html
"Apple. Developing Raster Printer Drivers. CUPS.org Documentation."
