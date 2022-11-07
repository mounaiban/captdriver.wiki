> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some marketing materials) is compression codec for 1-bit or bi-level monochrome images which makes use of [Run-Length Encoding](https://en.wiktionary.org/wiki/run-length_encoding#English) (RLE) and [Delta Encoding](https://en.wikipedia.org/wiki/Delta_encoding).

Images begin from one or more "key" or "seed" lines that encode a whole line. Key lines are RLE-compressed; contiguous repeated bytes are replaced by a single byte with a repeat count. Lines are dealt with a byte at a time, with each byte representing eight 1-bit pixels (this format is identical to [Netpbm P4](https://netpbm.sourceforge.net/doc/pbm.html)).

Delta encoding is applied on subsequent lines. Unchanged bytes from the previous line can be copied over. Changed bytes are encoded with RLE. Lines can be ended early with an End-of-Line (EOL) opcode that fills the rest of the line with bytes from the previous line. Lines can be repeated with a lone EOL opcode.

The compressed stream is terminated with an End-of-Page opcode. Unlike lines, pages cannot end early. All lines on a page must be encoded. If the content on a page doesn't reach the bottom, or if the page is a blank page, the first blank line must be encoded as a key line, and each subsequent line must be encoded by EOL opcodes.

No SCoA colour devices are known to exist, Canon has claimed that full colour support was only introduced  with the newer and distinct Hi-SCoA codec in a product brochure for the LBP2410.

# Opcodes

> Note: The SCoA format is not yet completely charted, and the following information may be subject to frequent changes.

## Syntax
All opcodes are bit-length, but aligned to start and end on byte boundaries. This allows the bit stream to be processed as a byte stream. **Multi-byte opcodes are read in big-endian order**.

### Data Opcodes
These opcodes encode data in a compressed form, and are shown in base-2 (`0b`). There are three parts to data opcodes: the *operation*, *counts* and *data*. Operations and counts are interleaved in the first bytes of the opcode. The data always comes next. **All counts are unsigned integers**.

#### One-byte opcode example

`0b00XXXYYY` `Z0..Zn`

The operation in this case is `0b00`. The first count is the 3-bit value `0bXXX` and the second count is the 3-bit value `0bYYY`. The multi-byte string `Z0` to `Zn` is the data.

#### Two-byte opcode examples

`0b100WWWWW` `0b00YYYXXX` `Z0..Zn`: operation `0b10000`, 8-bit count `0bWWWWWXXX` and 3-bit count `0bYYY`, data bytes `Z0` to `Zn`

`0b101WWWWW` `0b00YYYXXX` `R`: operation `0b10100`, 8-bit count `0bWWWWWXXX` and 3-bit count `0bYYY`, datum byte `R`

#### Three-byte opcode example

`0b100UUUUU` `0b101WWWWW` `0b11XXXYYY` `R`: operation `0b10010111`, 8-bit count `0bUUUUUYYY`, 8-bit count `0bWWWWWXXX`, datum byte `R`

### Control Opcodes
Control opcodes affect the decompressor's behaviour and are shown in base-16 (`0x`). These commands have no counts and cannot be compressed (although having a compressible EOL would have further increased efficiency).

## Opcode Table
> Please note that the opcodes have not yet been thoroughly verified.

There are three data decoding operations:
* `P(n)`: Copy `n` bytes from previous line
* `R(n, C)`: Repeat `n` times the a single byte `C`
* `N(n, S0...Sn)`: Write `n` new uncompressed bytes

The `+` operator herein concatenates the results of the operations.

| Opcode | Operation | Canonical Name (TBC) | Operation Description |
|--|--|--|--|
| `0b00YYYXXX` `S0..Sn` | `P(0bXXX) + N(0bYYY, S0..Sn)` | `CopyThenRaw` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) uncompressed bytes `S0` to `Sn` |
| `0b01YYYXXX` `C` | `P(0bXXX) + R(0bYYY, C)` | `CopyThenRepeat` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) repeats of `C` |
| `0b11XXXYYY` `C` `S0..Sn` | `R(0bXXX, C) + N(0bYYY, S0..Sn)` | `RepeatThenRaw` | `0bXXX` (1-7) repeats or `C`, then `0bYYY` (1-7) uncompressed bytes `S0` to `Sn`. |
| `0b100WWWWW` `0b00YYYXXX` `S0..Sn` | `P(0bWWWWXXX) + N(0bYYY, S0..Sn)` | `CopyThenRawLong` | `0bWWWWWXXX` (8-255) bytes from previous line, then `0bYYY` (1-7) uncompressed bytes `S0` to `Sn`. |
| `0b100WWWWW` `0b01YYYXXX` `C` | `P(0bWWWWXXX) + R(0bYYY, C)` | `CopyThenRepeatLong` | `0bWWWWWXXX` (8-255) bytes from previous line, then `0bYYY` (1-7) repeats of `C`. |
| `0b101WWWWW` `0b00XXXYYY` `C` `S0..Sn` | `R(0bWWWWXXX, C) + N(0bYYY, S0..Sn)` | `RepeatThenRawLong` | `0bWWWWWXXX` (8-255) repeats of `C`, then `0bYYY` (1-7) uncompressed bytes `S0` to `Sn` |
| `0b101XXXXX` `0b01WWWYYY` `C` `S0..Sn` | `R(0bWWW, C) + N(0bXXXXXYYY, S0..Sn)` | `RepeatThenRaw` | `0bWWW` (1-7) repeats of `C`, then `0bXXXXXYYY` (8-255) uncompressed bytes `S0` to `Sn`. |
| `0b101XXXXX` `0b10YYYWWW` `C`| `P(0bWWW) + P(0bXXXXXYYY, C)` | `CopyThenRepeatLong` | `0bWWW` (0-7) bytes from the previous line, then `0bXXXXXYYY` (8-255) repeats of `C` |
| `0b101XXXXX` `0b11YYYWWW` `S0..Sn` | `P(0bWWW) + N(0bXXXXXYYY, S0..Sn)` | `CopyThenRawLong` | `0bWWW` (0-7) bytes from the previous line, then `0bXXXXXYYY` (8-255) uncompressed bytes `S0` to `Sn` |
| `0b100UUUUU` `0b101XXXXX` `0b10YYYWWW` `C` | `P(0bUUUUUWWW) + R(0bXXXXXYYY, C)` | `CopyThenRepeatLong` | `0bUUUUUWWW` (8-255) bytes from previous line, then `0bXXXXXYYY` (8-255) repeats of `C`. |
| `0b100UUUUU` `0b101XXXXX` `0b11YYYWWW` `S0..Sn` | `P(0bUUUUUWWW) + R(0bXXXXXYYY, S0..Sn)` | `CopyThenRawLong` | `0bUUUUUWWW` (8-255) bytes from previous line then `0bXXXXXYYY` (8-255) uncompressed bytes `S0` to `Sn`.  |
| `0x40` | `NOP` | `NOP` | Dummy non-op. |
| `0x41` | `EOL` | `EOL` | End of line. Use bytes from the previous line for the rest of the current line. See *Line Buffer* in notes below for details. |
| `0x42` | `EOP` | `EOP` | End of page/picture. Don't decompress anything past this point. |
| `0x9f`/`0b10011111` | `n + 248` | `Extend` | Add 248 to the old byte count for old_Long+new and old_Long+repeat commands.<br>Can be used N times in a row for 248 * N bytes.<br>Identical to the first byte of old_Long+new and old_Long+repeat from 248 to 255 old bytes. |

## Notes

### Opcode Names
Canonical names were taken from a [disassembly of the `captfilter` command](https://github.com/agalakhov/captdriver/issues/33#issuecomment-1098299951) from the original Canon driver. `Copy` is currently understood as "copy from previous line", and `Raw` is currently understood as "uncompressed".

### Line Buffer and Old Bytes
To decode SCoA-encoded content, a buffer containing last decoded line must be kept. This buffer supplies data for "old" byte and EOL commands. 

The length of this buffer is the same as the line size. The buffer is assigned a pointer whose offset from the beginning of the buffer is kept in sync with the position on the line being decompressed. On CAPT printers, the beginning of the buffer corresponds with the left side of the printable area of the page.

Old byte commands copy a set number of bytes (determined by the counts of the command) to the current line from the same position in the line buffer.

An EOL fills the remainder of the current line with bytes from the previous line from the current position onwards, then resets the line buffer pointer to zero (the leftmost byte). The newly-decoded line then becomes the line buffer. If the line buffer pointer reaches the end this also happens, but without the need for an EOL.

#### Unknown captfilter behaviours
It is yet to be known how `captfilter` or printers handle the following:

* Data that run *past* the end of line. `captfilter`'s encoder is careful to keep lines shorter than the line size. It is currently assumed that excess data is discarded.

* Input images with a width that is not a multiple of eight.

* The initial state of the buffer before the first line is decompressed. For now, it is advisable to avoid using old byte opcodes for the first line.

### Extending Old Byte Count With the 0x9f Opcode
The old byte count on old_Long+new and old_Long+repeat may be extended beyond 255 bytes by using one or more `0x9f` commands at the start of the opcode. For example, `0x9f` `0b10000001` `0b01010010` `R` dumps 258 bytes from the previous line followed by two repeats of `R`. Likewise, `0x9f` `0x9f` `0b10000001` `0b01010010` `R` does the same with 506 old bytes. On a device with a maximum sheet size of 8.5 inches, only two `0x9f`'s are necessary to reach the end of the line at 600 dpi, at 8 pixels per byte.

# Support
Captdriver does not yet support SCoA compression, but there is [ongoing work to implement support](https://github.com/agalakhov/captdriver/issues/33).

# Decoder
An experimental working SCoA decoder is available from the [Studycapt](https://github.com/mounaiban/studycapt) repository. Instructions on its usage may be found in `README.md` of the source tree.

# References
Nicolas Boichat. LBP 810 and 1120 Driver [SPECS file](https://github.com/caxapyk/capt_lbp810-1120/blob/master/capt-0.1/SPECS). _Repository maintained by Alexander Sakharuk._

Canon (2003-12-01). Laser Shot LBP-2410 Colour Laser Printer. ICAN0275. SHA256: `250b5113a5986daf90ad2a44df683fa7afafb468a9635d4a8f1e86733b5d608b`

# Further Reading

**PackBits Compression**, described in detail in Section 9 of the [TIFF 6.0 Specification](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.html) (1992-06-03). SCoA appears to have been influenced by PackBits, which similarly divides the data into uncompressed and compressed regions.

**pbm - Netpbm bi-level image format**. See [The Layout](http://netpbm.sourceforge.net/doc/pbm.html).

**Mode 9 Compression** as specified in Chapter 4 Section 6.3.8 of the [Brother Printer Technical Reference Guide](https://download.brother.com/welcome/doc002907/Tech_Manual_AD.pdf) implements similar delta coding techniques on Brother printers.
* Alternate download link: [Brother HL-2132 Manuals](https://support.brother.com/g/b/manualtop.aspx?c=au&lang=en&prod=hl2132_eu_as) (click on the Download link to the Command Reference Guide for Software Developers. The manual is also linked from information pages for most other laser printer products on the Brother website.

# Acknowledgements
This document is based on findings by Nicolas Boichat and documented in the source files of the [LBP810 and 1120 driver](https://www.boichat.ch/nicolas/capt/).
