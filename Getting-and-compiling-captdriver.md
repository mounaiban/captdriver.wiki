# About
This guide describes the procedure currently recommended for 
downloading and compiling captdriver 0.1.x on a GNU/Linux system.

# Prerequisites
**This guide assumes that you have successfully completed Stage 1,
which sets up a  build environment on your system.** If you haven't 
done so, please do it now or you will not be able to proceed to
the build stage. You should be able to find the right guide for
setting up the build system in the [unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide).

# Downloading
You can choose to get captdriver using two methods:

* Downloading the ZIP file, if you are an end user who needs
  to get captdriver up and running quick.

* Cloning the repository with Git. You need Git installed
  to do this.

There are also two ([out of many](https://github.com/agalakhov/captdriver/network/members)) sources you can
get captdriver from:

* Mounaiban's repository (this one!), which may have features
  not found on other forks of captdriver.

* [Alexey Galakhov's repository](https://github.com/agalakhov/captdriver),
  the **original source** of captdriver, which has a cleaner 
  codebase and commit history.

## Downloading captdriver in a ZIP file
Simply click on the Clone or Download link in the repository's
Code view (the one with the files and directories, and the
README file at the bottom).

## Downloading captdriver with Git
In a directory on your system set aside for source code, either
```
git clone https://github.com/mounaiban/captdriver.git
```
OR to clone from the **original source**
```
git clone https://github.com/agalakhov/captdriver.git
```
# Compiling
This is perhaps the most fun part of setting up captdriver.

If you downloaded the ZIP file, switch to the directory where
you extracted the files to.

If you downloaded by cloning with git, switch to the source 
tree directory created by the cloning process.
 
To begin the build process, run these commands in order,
inside the source tree's root (same directory as README):

```
aclocal
autoconf
automake --add-missing
./configure
make
make ppd
```
When successful the build process will leave several important
files:

* `rastertocapt` in the `src/` subdirectory

* A new sub-directory, `ppd` which contains the PPD files that
  will be used in the last stage of the installation.

You will then be ready to go on to the next step. [Return to the
unified guide](https://github.com/mounaiban/captdriver/wiki/Building-and-Installing-captdriver:-A-Unified-Guide#building-and-installation), then go to the correct Stage 3/Installation guide.

# References
[LBP2900 Printer on Linux](https://brain.cdauth.eu/2014/01/16/canon-lbp2900-printer-on-linux/). Candid's Brain. 2014-01-16.