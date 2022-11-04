> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some marketing materials) is a compression codec which makes use of [Run-Length Encoding](https://en.wiktionary.org/wiki/run-length_encoding#English) (RLE) and [Delta Encoding](https://en.wikipedia.org/wiki/Delta_encoding). Input and output data are split up into lines of a predetermined length, the Line Size, in bytes.

During encoding, "key" or "seed" lines that encode a whole line are created. RLE is applied, compressing contiguous repeated bytes to a single byte with a repeat count.

Delta encoding is applied on subsequent "delta" lines. Parts that have not changed from the previous line *when uncompressed* are skipped over, while parts that have changed are encoded with RLE. Delta lines can be ended early with an End-of-Line (EOL) opcode that leaves the rest of the line unchanged from the previous one. Lines identical to the previous can be encoded with a single EOL opcode.

The compressed stream is terminated with an End-of-Page opcode. Unlike lines, pages cannot end early. All lines on a page must be encoded; if a page is empty past a certain line, the first empty line after the content ends is encoded (delta or not) and the rest of the page is padded with EOL opcodes.

All SCoA printer devices support monochrome (black-and-white) printing only. The decompressed image is a 1bpp (bi-level) bitmap. The pixel format is the same as PBM P4; eight pixels in a row are packed into a single byte. Colour printer support was only introduced along with the newer and distinct Hi-SCoA codec, according to a product brochure for the LBP2410 by Canon Australia.

# Opcodes

> Note: The SCoA format is not yet completely charted, and the following information may be subject to frequent changes.

## Syntax
All opcodes are bit-length, but aligned to start and end on byte boundaries. This allows the bit stream to be processed as a byte stream. **Multi-byte opcodes are read in big-endian order**.

### Data Opcodes
These opcodes encode data in a compressed form, and are shown in base-2 (`0b`). There are three parts to data opcodes: the *operation*, *counts* and *data*. The first three are packed into bytecodes from one to three bytes. **All counts are unsigned integers**. The data follows immediately afterwards for the same number of bytes declared by the total count.

The bit layout of a one-byte opcode is shown like:

`0b00XXXYYY` `Z0..Zn`

The operation in this case is `0b00`. The first count is the 3-bit value `0bXXX` and the second count is the 3-bit value `0bYYY`. The multi-byte string `Z0` to `Zn` is the data.

Here are some more examples, with two- and three-byte opcodes:

`0b100WWWWW` `0b00YYYXXX` `Z0..Zn`: operation `0b10000`, 8-bit count `0bWWWWWXXX` and 3-bit count `0bYYY`, data bytes `Z0` to `Zn`

`0b101WWWWW` `0b00YYYXXX` `R`: operation `0b10100`, 8-bit count `0bWWWWWXXX` and 3-bit count `0bYYY`, datum byte `R`

`0b100UUUUU` `0b101WWWWW` `0b11XXXYYY` `R`: operation `0b10010111`, 8-bit count `0bUUUUUYYY`, 8-bit count `0bWWWWWXXX`, datum byte `R`

### Control Opcodes
Control opcodes affect the decompressor's behaviour and are shown in base-16 (`0x`). These commands have no counts. Control opcodes cannot be compressed (although having a compressible EOL would have further increased efficiency).

## Opcode Table
> Please note that the opcodes have not yet been thoroughly verified.

| Opcode | Name (suggested) | Canonical Name (TBC) | Operation Description |
|--|--|--|--|
| `0b00YYYXXX` `Z0..Zn` | old + new | `CopyThenRaw` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) uncompressed bytes `Z0` to `Zn` |
| `0b01YYYXXX` `R` | old + repeat | `CopyThenRepeat` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) repeats of `R` |
| `0b11XXXYYY` `R` `Z0..Zn` | repeat + new | `RepeatThenRaw` | `0bXXX` (1-7) repeats or `R`, then `0bYYY` (1-7) uncompressed bytes `Z0` to `Zn`. |
| `0b100WWWWW` `0b00YYYXXX` `Z0..Zn` | old_Long + new | `CopyThenRawLong` | `0bWWWWWXXX` (8-255) bytes from previous line, then `0bYYY` (1-7) uncompressed bytes `Z0` to `Zn`. |
| `0b100WWWWW` `0b01YYYXXX` `R` | old_Long + repeat | `CopyThenRepeatLong` | `0bWWWWWXXX` (8-255) bytes from previous line, then `0bYYY` (1-7) repeats of `R`. |
| `0b101WWWWW` `0b00XXXYYY` `R` `Z0..Zn` | repeat_Long + new | `RepeatThenRawLong` | `0bWWWWWXXX` (8-255) repeats of `R`, then `0bYYY` (1-7) uncompressed bytes `Z0` to `Zn` |
| `0b101XXXXX` `0b01WWWYYY` `R` `Z0..Zn` | repeat + new_Long | `RepeatThenRaw` | `0bWWW` (1-7) repeats of `R`, then `0bXXXXXYYY` (8-255) uncompressed bytes `Z0` to `Zn`. |
| `0b101XXXXX` `0b10YYYWWW` `R`| old + repeat_Long | `CopyThenRepeatLong` | `0bWWW` (0-7) bytes from the previous line, then `0bXXXXXYYY` (8-255) repeats of `R` |
| `0b101XXXXX` `0b11YYYWWW` `Z0..Zn` | old + new_Long | `CopyThenRawLong` | `0bWWW` (0-7) bytes from the previous line, then `0bXXXXXYYY` (8-255) uncompressed bytes `Z0` to `Zn` |
| `0b100UUUUU` `0b101XXXXX` `0b10YYYWWW` `R` | old_Long + repeat_Long | `CopyThenRepeatLong` | `0bUUUUUWWW` (8-255) bytes from previous line, then `0bXXXXXYYY` (8-255) repeats of `R`. |
| `0b100UUUUU` `0b101XXXXX` `0b11YYYWWW` `Z0..Zn` | old_Long + new_Long | `CopyThenRawLong` | `0bUUUUUWWWW` (8-255) bytes from previous line then `0bXXXXXYYY` (8-255) uncompressed bytes `Z0` to `Zn`.  |
| `0x40` | NOP | `NOP` | Dummy non-op. |
| `0x41` | EOL | `EOL` | End of line. Use bytes from the previous line for the rest of the current line. See *Line Buffer* in notes below for details. |
| `0x42` | EOP | `EOP` | End of page/picture. Don't decompress anything past this point. |
| `0x9f`/`0b10011111` | extend_old_Long | `Extend` | Add 248 to the old byte count for old_Long+new and old_Long+repeat commands.<br>Can be used N times in a row for 248 * N bytes.<br>Identical to the first byte of old_Long+new and old_Long+repeat from 248 to 255 old bytes. |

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
