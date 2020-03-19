# Prerequisites
**This guide assumes that you have successfully built captdriver
from source.** A successful build or compilation is indicated by 
the absence of error messages in any stage of the build process,
and the presence of a binary named `rastertocapt` in the `src/`
subdirectory of the source code directory (source tree).

If you have not built captdriver yet, please complete the build
process before proceeding. You may find the build guides in this
wiki helpful.

# Procedure
After a successful build, you should have a copy of the binary
named `rastertocapt` in the `/usr/local/bin` directory.
Copy the `rastertocapt` to the CUPS directories to install the
driver:

```
sudo cp -p /usr/local/bin/rastertocapt $(cups-config --serverbin)/driver/
sudo ln -sf $(cups-config --serverbin)/driver/rastertocapt $(cups-config --serverbin)/filter/rastertocapt
```

The above example places a copy of `rastertocapt` in the `driver/`
subdirectory inside the CUPS directory, then creates a link with the
same name to the driver from the `filter/` directory.

# Notes
i. The `$(cups-config --serverbin)` command expands to the full 
   (absolute) path to the CUPS directory. Although `/usr/lib/cups/`
   seems to be a popular choice by a wide margin, this command is used,
   just in case the location of the CUPS directory is different from
   expected.

ii. `rastertocapt` functions both as a *filter* and *driver* in CUPS
    terminology: it communicates with the printer as while converting
    the print data to a CAPT-compatible format. This is why the 
    installation process makes `rastertocapt` accessible from both the
    `driver/` and `filter/` directories.

