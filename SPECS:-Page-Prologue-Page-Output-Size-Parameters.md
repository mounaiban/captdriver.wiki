# Foreword
The following tables contain parameters that are thought to be related to the page output size, gathered from the proprietary drivers. Page parameters are sent to the printer with the ``CAPT_SET_PARM_PAGE`` command (code ``0xA0D0``).

On Microsoft Windows, the Page Size and Output Size settings is found on the Page Setup tab in the Printing Preferences dialog box.

# Reference Drivers
* LBP3000: CAPT Driver R1.5, Version 3.30 for Windows
  * Self-extracting archive SHA256 checksum: ``0510c097146674faf75b741ade6834ff55cbaaa696753a8b16d0e339abb20ed1``
  * Output sizes are ordered by their appearance on the Print Preferences dialog box.

# Parameters

## Canon LBP3000
Page Size (input size) has been set to A4 for each output size for this printer.

Output Size | Byte ``0x05`` |
------------|---------------| 
Match Page Size | 0x02
Letter | 0x0D
Legal | 0x0C
Executive | 0x0A
A5 | 0x03
B5 | 0x07
A4 | 0x02
Envelope Monarch | 
Envelope COM10 | 
Envelope DL | 
Envelope C5 | 
Index Card | 
Custom

# References
`SPECS`. Captdriver source tree.

`src/capt-command.h`. Captdriver source tree.