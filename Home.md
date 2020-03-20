# About
Captdriver is a free and open-source driver for Canon 
printers that only accept the proprietary Canon Advanced
Printing Technology (CAPT) data stream format. This includes
a significant part of, but not the entire Canon laser printer
lineup with an LBP- model number. [Some other Canon lasers 
from the D- or imageRUNNER series have been reported to use 
CAPT as well][ibm].

In CUPS terminology, [captdriver is a *filter*][cups-raster-driver]
which converts data to be printed into the CAPT format. 

This project aims to only support printers which only accept
CAPT data streams. Support for Canon printers that accept
industry-standard open formats such as Printer Control Language
(PCL) and Encapsulated PostScript (EPS) are beyond the scope 
of this project, as it is believed that these devices are 
better supported through existing stable and mature CUPS
backends.

This driver is an onging work in progress, based on the works
of Rildo Pragana, Nicholas Boichat, Alexey Galakhov, Benoit Bolsee
as well as Vitaliy Tomin.

## Status
[Alexey Galakhov](https://github.com/agalakhov) has pretty much nailed it with the CAPT data stream 
format and control routines, but more work is needed before 
captdriver can match the experience in macOS and Windows. At 
this stage contributions from the wider community is pretty
much necessary to make any further progress with captdriver's
compatibility.

Captdriver is currently pre-alpha quality and is largely
untested. The driver has only been confirmed to work with a fraction
of the [[targeted printers|CAPT only Canon Printers]]. Help with
expanding the list of supported printers, and with improving 
reliability is wanted, and would be greatly appreciated

End users willing to build and manually install the drivers are
also welcome to try these drivers, but _only at their own risk_.

### Successful Cases
The driver has been recently tested at time of writing to work with
a Canon Laser Shot LBP 3000 from Xubuntu 18.04.1 (with CUPS 2.2.7),
see [[this page|Success Case: LBP3000, Xubuntu 18.04 with CUPS 2.2.7]] for more
details.

Success with the LBP 2900 has also been reported. Reports on more 
devices are wanted and welcome.

## A Note About This Fork
This repository is merely a curated version of [Alexey Galakhov's 
repository](https://github.com/agalakhov/captdriver).
The codebase will be kept identical for the time 
being; the only changes that will be made for now would be
limited to the the addition of documentation and helper scripts.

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

* Debian 10.3 with XFCE: Building on Debian, Installing on GNU/Linux,
  Configuring on XFCE
* Fedora Workstation 31: Building on Fedora, Installing on GNU/Linux,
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
few minor annoyances), support via CUPS on other operating
systems^, particularly GNU/Linux, was found to be frustrating 
to install and use at best.

This project aims to produce a free and open-source 
alternative to the proprietary drivers that can be maintained
by the general public with the hope that, through contributions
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
