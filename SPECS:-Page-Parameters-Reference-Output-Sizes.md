# Foreword
The following tables contain parameters that are thought to be related to the page output size, gathered from the page prologue sent by the proprietary drivers to the printer during the page prologue. Page parameters are sent to the printer with the ``CAPT_SET_PARM_PAGE`` command (code ``0xD0A0``). Given that a CAPT command header is four bytes and the parameters begin on the fifth byte, byte offsets shown are _counted from zero relative to the fifth byte of the whole command_.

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
> _PROTIP_: The LBP3000 is a little endian machine.

Output Size | Size ID (Byte 4)| Bounds\* A & B (B.22-25)     |Bytes/Line (B.26-27)|Lines (B.28-29)|Paper Size (B.30-33)|
------------|-----------------|-----------------------------|----------|----------|---------------------------|
Match Page Size | ``0x02``    |``0x0078`` ``0x0060``(120 96)|``0x0250``(592)|``0x1A78``(6776)|``0x1360`` ``0x1B66``(4960 7014)|
Letter      | ``0x0D``        |``0x0078`` ``0x0060``        |``0x0260``(608)|``0x18DA``(6362)|``0x13EC`` ``0x19C8`` (5100 6600)|
Legal       | ``0x0C``        |``0x0078`` ``0x0060``        |``0x0260``(608)|``0x1FE2``(8162)|``0x13EC`` ``0x20D0``(5100 8400)|
Executive   | ``0x0A``        |``0x0078`` ``0x0060``        |``0x0204``(516)|``0x17AE``(6062)|``0x10FE`` ``0x189C``(4350 6300)|
A5          | ``0x03``        |``0x0078`` ``0x0060``        |``0x0198``(408)|``0x1272``(4722)|``0x0DA8`` ``0x1360``(3496 4960)|
B5          | ``0x07``        |``0x0078`` ``0x0060``        |``0x01FC``(508)|``0x16C8``(5832)|``0x10CA`` ``0x17B6``(4298 6070)|
A4          | ``0x02``        |``0x0078`` ``0x0060``        |``0x0250``(592)|``0x1A78``(6776)|``0x1360`` ``0x1B66``(4960 7014)|
Envelope Monarch | ``0x17``   |``0x00EC`` ``0x00EC`` (236 236)|``0x00E8``(232)|``0x0FBC``(4028)|``0x0918`` ``0x1194``(2328 4500)|
Envelope COM10 | ``0x16``     |``0x00EC`` ``0x00EC``          |``0x00FC``(252)|``0x146C``(5228)|``0x09AE`` ``0x1644``(2478 5700)|
Envelope DL | ``0x18``        |``0x00EC`` ``0x00EC``          |``0x010C``(268)|``0x1274``(4724)|``0x0A26`` ``0x144C`` (2598 5196)|
Envelope C5 | ``0x15``        |``0x00EC`` ``0x00EC``          |``0x01A4``(420)|``0x1348``(4936)|``0x0EF2`` ``0x1520`` (3826 5408)|
Index Card  | ``0x40``        |``0x00EC`` ``0x00EC``          |``0x00A8``(168)|``0x09E0``(2528)|``0x0708`` ``0x0BB8`` (1800 3000)|
Custom 5x5in | ``0x13``       |``0x0076`` ``0x005E``(118 94)  |``0x015C``(348)|``0x0ACC``(2764)|``0x0BB8`` ``0x0BB8``(3000 3000)|
Custom 6x6in | ``0x13``       |``0x0076`` ``0x005E``          |``0x01A8``(424)|``0x0D24``(3364)|``0x0E10`` ``0x0E10``(3600 3600)|
Custom 7x7in | ``0x13``       |``0x0076`` ``0x005E``          |``0x01F0``(496)|``0x0F7C``(3964)|``0x1068`` ``0x1068``(4200 4200)|
Custom 8x8in | ``0x13``       |``0x0076`` ``0x005E``          |``0x023C``(572)|``0x11D4``(4564) |``0x12C0`` ``0x12C0``(4800 4800)|
Custom 2πx2π in\^| ``0x13``   |``0x0076`` ``0x005E``          |``0x01BC``(444)|``0x0DCA``(3530) | ``0x0EB6`` ``0x0EB6``(3766 3766)| 
Custom 123x321mm| ``0x13``    |``0x0076`` ``0x005E``          |``0x0150``(336)|``0x1CB2``(7346) | ``0x0B58`` ``0x1D9E``(2904 7582)|
 
\* Previously thought to have been document margins, but appears to be device imaging parameters. Changing the margins in the document does not seem to affect this value.

\^ Rounded to 6.28x6.28in

### Observations for LBP3000
Paper size is pixel size at 600dpi, width specified before height.

Bytes per line is consistently ``next_div_by_4( WIDTH - (BOUNDS_A * 2) )``, where ``next_div_by_4`` is a function to get the next highest integer divisible by four.

Line count is consistently ``HEIGHT - (BOUNDS_A * 2)`` for custom and envelope sizes, and ``HEIGHT - (BOUNDS_A * 2)+2`` for standard document sizes.

# References
`SPECS`. Captdriver source tree.

`src/capt-command.h`. Captdriver source tree.