# Mounaiban's LBP3000 Support Test Results
As of commit 1106978, the LBP3000 has been informally verified to 
be working correctly on the following operating systems and versions
of CUPS:

* Debian 10.3 (CUPS 2.2.10)
* CentOS 8.1.1911 (CUPS 2.2.6)
* Fedora 32 Beta (CUPS 2.3.1)

CUPS USB Quirks were disabled during the test.

# Methodology
The following functionalities were tested:
* Accuracy of page layout: contents should be correctly scaled onto
  the page, and not be cut off or finish too far from the edge of the
  page
* Job-to-job continuity: the printer should be able to continue with
  the next without needing to restart. This was performed three times
  per test.
* Plain text output: the printer should be able to handle plain text
  from a text editor and standard input from a terminal.
* Mixed raster and vector graphics: the printer should be able to handle
  formatted text (which are mainly implemented as vector graphics) with
  embedded or linked pictures. The results of image searches on various
  search engines were used as test subjects.
