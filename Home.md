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

This project is based on the works of Rildo Pragana, Nicolas Boichat, 
Alexey Galakhov, Benoit Bolsee as well as Vitaliy Tomin.

# Building and Installing Captdriver
This driver must be manually compiled and installed. Guides for
building, installation and configuration are kept on
separate pages due to the insurmountable number of possible
configurations between different operating systems. These
differences affect the way CUPS drivers are installed.

To get started, go to the [unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide),
and identify your operating system to pick the right guides for
installation. Also check out the [[Installation Examples]], just
in case you may find it useful.

# Status
[Alexey Galakhov](https://github.com/agalakhov) has pretty 
much nailed it with the data stream format and communications
protocol, and the driver performs well in essential printing
tasks with simple page layouts.

However, device compatibility is still pretty narrow, and 
preparation of pages with complex layouts can be slow, in the
order of a minute or more in informal tests.

Work on early-stage support for SCoA printers has begun, in
another [fork by Oleg Sazonov](https://github.com/ra1nst0rm3d/captdriver),
starting with the LBP1120.

Extra features such as drum cleaning, detection of service
errors and Automatic Image Refinement are yet to be implemented.

The driver currently only recognises a few out of the many
[[targeted printers|List of CAPT only Canon Printers]]. Help with
widening support, adding missing features, improving reliability 
and testing is wanted, and would be greatly appreciated.

End users with supported printers are also welcome to try the driver,
under the condition that users will be using this software 
_at their own risk_. This software is licensed under the terms and 
conditions of the [GNU General Public License, Version 3](https://www.gnu.org/licenses/gpl-3.0.html).

### Device Support
The following printer-host-operating system combinations have been
found to work:
* **LBP2900**
  * x86-64(?): [Manjaro](https://github.com/mounaiban/captdriver/commit/18797c4c8edf916add31c09a2c527cf284021e14#r38564278),
[Void Linux](https://github.com/mounaiban/captdriver/discussions/12)
  * ARMv7: Ubuntu 19.10
* **LBP3000**
  * x86-64: Debian 10.6, 10.7, Fedora 32
  * aarch64/ARMv8-A: Alpine Linux 3.12

**LBP3010** support has not been tested since commit 6938395.

**LBP3100** support has been verified by at least one user (with an LBP3108) using [Galakhov's original version](https://github.com/agalakhov/captdriver/issues/13).

**LBP1120** support is being implemented, see [Sazonov's fork](https://github.com/ra1nst0rm3d/captdriver).

All tests on ARM-based systems were run on Raspberry Pi computers.
An ongoing issue prevents the driver from working with the LBP2900
on some hosts running GNU/Linux with libusb 1.0.22 and earlier.
This issue is discussed in greater detail in the following 
conversations:

* https://github.com/mounaiban/captdriver/commit/18797c4c8edf916add31c09a2c527cf284021e14#r38572647
* https://github.com/mounaiban/captdriver/issues/3
* https://github.com/agalakhov/captdriver/issues/7

## A Note About This Fork
The [original captdriver codebase](https://github.com/agalakhov/captdriver)
is maintained by Galakhov, and has a cleaner codebase and commit
history.

This fork is concerned mainly with three issues:

1. Maintaining support for the LBP3000

2. Maintaining build and test suites to allow captdriver to be
   easily updated to be run on new versions of CUPS and
   operating systems.

3. Maintaining reliability with the goal of making captdriver
   meet quality standards for inclusion in official repositories
   of various package distribution systems.

This fork may contain features and bugs which may not be present
in Galakhov's original repository or [the other forks](https://github.com/agalakhov/captdriver/network/members).

# Motivations
At time of writing, the only supported way to use CAPT-only
printers is to install proprietary drivers from Canon.
While support is reliable in Windows and macOS (with a
few minor annoyances), the process of setting up the
proprietary CUPS driver and getting it to work on other 
operating systems^, especially GNU/Linux, was found to be 
frustrating.

This project aims to produce a free and open-source alternative
driver that can be maintained by the general public. It is
hoped that, through contributions from the greater community, a 
reliable and trouble-free experience can be finally achieved with
these printers on alternative operating systems.

> ^ macOS (nee OS X, nee Mac OS X) is assumed to be the only 
> operating system to date that has consistently provided reliable
> support for CAPT-only printers via CUPS with the proprietary
> drivers.

# Further Reading and Other Resources
Details of the CAPT format, including printer control protocols,
status registers and compression algorithms are documented in the 
`SPECS` file. While incomplete and expected to contain errors and 
omissions, help with expanding it and making corrections is greatly
appreciated.

[ibm]: https://www-01.ibm.com/support/docview.wss?uid=nas8N1019527
"IBM. IBM Information on Printers by Canon. IBM Support. 
Reference #N1019527. Updated 2017-03-28."

[cups-raster-driver]: https://www.cups.org/doc/raster-driver.html
"Apple. Developing Raster Printer Drivers. CUPS.org Documentation."

Please also check out the following repositories:

* [anticapt][anticapt]: Galakhov's original experiments in
  reverse-engineering Hi-SCOA compression

* [Studycapt][studycapt]: a repository of diagnostic and miscellaneous
  programs for *studying* the CAPT protocol.

[anticapt]: https://github.com/agalakhov/anticapt

[studycapt]: https://github.com/mounaiban/studycapt
