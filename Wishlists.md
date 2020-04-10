# Not-So-Long Term Wishlist
* Automatic integration testing system for quickly verifying
  a printer's functionality against multiple CUPS versions.

  * This may be possible with containers, as captdriver does
    not use any host system, kernel or operating system-specific
    features. 

* Cleaning mode support

* Instructions on building and installation on FreeBSD, 
  openSUSE Leap, Alpine Linux and  Arch Linux.

* Job cancellation (by catching ``SIGTERM``)

  * The driver currently does not correctly handle job cancellations
    as specified by CUPS in the [Filter and Backend programming guidelines](https://www.cups.org/doc/api-filter.html). Incorrect handling of job cancellations may prevent the
    next job after a cancellation from starting, requiring a tedious
    double-cancellation to get the printer running again.

* Process for readying captdriver for inclusion in GNU/Linux
  distribution repositories

* Standardised build environment

# Long-Term Wishlist
* CAPT protocol documentation
  
  * The `SPECS` file looks like it's missing a lot of details
    that have been discovered in the meantime, and are actually
    already in use by the driver.

* Support for more printers!

* Less important features that are still nice to have:

  * Dithering method selection

  * Toner density control (like Toner Save, but with more
    levels of control)
