# Foreword
The following tables contain parameters that are thought to be related to the page output size, gathered from the page prologue sent by the proprietary drivers to the printer during the page prologue. Page parameters are sent to the printer with the ``CAPT_SET_PARM_PAGE`` command (code ``0xA0D0``).

On Microsoft Windows, the Page Size and Output Size settings is found on the Page Setup tab in the Printing Preferences dialog box.

# Drivers and Applications
* **LBP3000: CAPT Driver R1.5, Version 3.30 for Windows**
  * Self-extracting archive SHA256 checksum: ``0510c097146674faf75b741ade6834ff55cbaaa696753a8b16d0e339abb20ed1``
  * Output sizes are ordered by their appearance on the Print Preferences dialog box.
  * All data collected from jobs launched from **WordPad**.

# Parameters
All settings were reset to defaults except for Page Size.

## Canon LBP3000
Page Size (input size) has been set to A4 for each output size for this printer.

Output Size | Size ID (Byte 5)| Margins (B.22-25)                  |Bytes/Line (B.26-27)|Lines (B.28-29)|Paper Size (B.30-33)|
------------|-----------------|-----------------------------------|--------------------|---------------|---------------------------|
Match Page Size | ``0x02``    |``0x78 0x00`` ``0x60 0x00``(120 96)|``0x50 0x02``|``0x78 0x1A``|``0x60 0x13`` ``0x66 0x1B``|
Letter      | ``0x0D``        |``0x78 0x00`` ``0x60 0x00``        |``0x60 0x02``|``0xDA 0x18``|``0xEC 0x13`` ``0xC8 0x19``|
Legal       | ``0x0C``        |``0x78 0x00`` ``0x60 0x00``        |``0x60 0x02``|``0xE2 0x1F``|``0xEC 0x13`` ``0xD0 0x20``|
Executive   | ``0x0A``        |``0x78 0x00`` ``0x60 0x00``        |``0x04 0x02``|``0xAE 0x17``|``0xFE 0x10`` ``0x9C 0x18``|
A5          | ``0x03``        |``0x78 0x00`` ``0x60 0x00``        |``0x98 0x01``|``0x72 0x12``|``0xA8 0x0D`` ``0x60 0x13``|
B5          | ``0x07``        |``0x78 0x00`` ``0x60 0x00``        |``0xFC 0x01``|``0xC8 0x16``|``0xCA 0x10`` ``0xB6 0x17``|
A4          | ``0x02``        |``0x78 0x00`` ``0x60 0x00``        |``0x50 0x02``|``0x78 0x1A``|``0x60 0x13`` ``0x66 0x1B``|
Envelope Monarch | ``0x17``
Envelope COM10 | ``0x16``
Envelope DL | ``0x18``
Envelope C5 | ``0x15``
Index Card  | ``0x40``
Custom      | ``0x13``

# References
`SPECS`. Captdriver source tree.

`src/capt-command.h`. Captdriver source tree.