> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some marketing materials) is a compression codec which makes use of [Run-Length Encoding](https://en.wiktionary.org/wiki/run-length_encoding#English) (RLE) and [Delta Encoding](https://en.wikipedia.org/wiki/Delta_encoding). Input and output data are split up into lines of a predetermined length, the Line Size, in bytes.

During encoding, "key" or "seed" lines that encode a whole line are created. RLE is applied, compressing contiguous repeated bytes to a single byte with a repeat count.

Delta encoding is applied on subsequent "delta" lines. Parts that have not changed from the previous line *when uncompressed* are skipped over, while parts that have changed are encoded with RLE. Delta lines can be ended early with an End-of-Line (EOL) opcode that leaves the rest of the line unchanged from the previous one. Lines identical to the previous can be encoded with a single EOL opcode.

The compressed stream is terminated with an End-of-Page opcode. Unlike lines, pages cannot end early. All lines on a page must be encoded; if a page is empty past a certain line, the first empty line after the content ends is encoded (delta or not) and the rest of the page is padded with EOL opcodes.

On monochrome (black-and-white) printer devices, the decompressed image is a 1bpp (bi-level) bitmap. The pixel format is the same as PBM P4; eight pixels in a row are packed into a single byte. The format used by SCoA colour (CMYK) printers is not yet known.

# Opcodes

> Note: The SCoA format is not yet completely charted, and the following information may be subject to frequent changes.

## Syntax
All opcodes are bit-length, but aligned to end on bytes. **Multi-byte opcodes are read in big-endian order**.

### Compression Opcodes
Compression opcodes describe the data in encoded form, and are shown in base-2 (`0b`). The symbols `A` and `B` represent the layout of the byte and the position of the command's arguments. **All arguments are unsigned integers**.

In the following example:

`0b00BBBAAA`

The opcode in this case is `0b00`. The first argument is B, a 3-bit value `0bBBB` and the second argument is A, a 3-bit value `0bAAA`.

Some opcodes span two bytes and have argument values like:

`0b101AAAAA 0b00BBBAAA`

The first argument A is an 8-bit value `0bAAAAAAAA` where the highest 5 bits are on the first byte and the lowest 3 bits are on the second. The second argument B is a 3-bit value `0bBBB` sandwiched between the bits for the first argument.

Operands are shown as `X` and `Y`. There are no commands with more than two operands. Operands of arbitrary length are shown like `X0..Xn`.

### Control Opcodes
Control opcodes affect the decompressor's behaviour and are shown in base-16 (`0x`). These commands have no arguments. Control opcodes cannot be compressed (although having a compressible EOL would have further increased efficiency).

## Opcode Table
> Please note that the opcodes have not yet been thoroughly verified.

| Opcode | Name (suggested) | Canonical Name (TBC) | Comment |
|--|--|--|--|
| `0b01YYYXXX` `R` | old + repeat | `CopyThenRepeat` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) repeats of `R` |
| `0b101YYYYY` `0b10YYYXXX` `R`| old + repeat_Long | `CopyThenRepeatLong` | `0bXXX` (0-7) bytes from the previous line, then `0bYYYYYYYY` (8-255) repeats of `R` |
| `0b00YYYXXX` `Z0..Zn` | old + new | `CopyThenRaw` | `0bXXX` (0-7) bytes from previous line then `0bYYY` (1-7) uncompressed bytes `Z0` to `Zn` |
| `0b101YYYYY` `0b11YYYXXX` `Z0..Zn` | old + new_Long | `CopyThenRawLong` | `0bXXX` (0-7) bytes from the previous line, then `0bYYYYYYYY` (8-255) uncompressed bytes `Z0` to `Zn` |
| `0x9f` | extend_old_Long | `Extend` | Add 248 to the old byte count for old_Long+new and old_Long+repeat commands |
| `0b100AAAAA` `0b00BBBAAA` `X0..Xn` | old_Long + new | `CopyThenRawLong` | A (8-255) bytes from previous line then B (1-7) uncompressed bytes. |
| `0b100AAAAA` `0b101BBBBB` `0b11BBBAAA` `Y0..Yn` | old_Long + new_Long | `CopyThenRawLong` | A (8-255) bytes from previous line then B (8-255) uncompressed bytes  |
| `0b100AAAAA` `0b01BBBAAA` `X` | old_Long + repeat | `CopyThenRepeatLong` | A (8-255) bytes from previous line then B (1-7) repeated bytes |
| `0b100AAAAA` `0b101BBBBB` `0b10BBBAAA` `X` | old_Long + repeat_Long | `CopyThenRepeatLong` | A (8-255) bytes from previous line then B (8-255) repeated bytes |
| `0b01AAA000` `X` | repeat | `RepeatX` | A (1-7) repeated bytes. Could be "zero old + repeat" bytes. |
| `0b11AAABBB` `X` `Y0..Yn` | repeat + new | `RepeatThenRaw` | A (1-7) repeated bytes, then B (1-7) uncompressed bytes\* |
| `0b101AAAAA` `0b01BBBAAA` `X0..Xn` | repeat + new_Long | `RepeatThenRaw` | B (1-7) repeated bytes, then A (8-255) uncompressed bytes. |
| `0b101AAAAA` `0b00AAABBB` `X` `Y0..Yn` | repeat_Long + new | `RepeatThenRawLong` | A (8-255) repeated bytes, then B (1-7) uncompressed bytes |
| `0x40` | NOP | `NOP` | Dummy non-op. |
| `0x41` | EOL | `EOL` | End of line. Dump line buffer to output, return line buffer pointer to zero. |
| `0x42` | EOP | `EOP` | End of page/picture. Don't decompress anything past this point. |

## Notes

### Opcode Names
Canonical names were taken from a [disassembly of the `captfilter` command](https://github.com/agalakhov/captdriver/issues/33#issuecomment-1098299951) from the original Canon driver. `Copy` is currently understood as "copy from previous line", and `Raw` is currently understood as "uncompressed".

### Line Buffer
The printer device keeps track of the last line printed with a Line Buffer. The initial state of the buffer is currently unknown. For now, it is advisable to avoid using old byte opcodes for the first line.

It is not completely known when `captfilter` rounds page raster widths up or down from the original uncompressed raster.

An End-of-Line resets the line buffer pointer to zero (the leftmost byte).

If the line buffer pointer reaches the end of the buffer, a `0x41` is implied, and the line buffer pointer returns to zero. It is not known what happens to data that run *past* the end; the Canon encoder in `captfilter` is careful to ensure that uncompressed lines are the same size as the line buffer or smaller.

### Old Bytes
Old Bytes refer to bytes unchanged from the uncompressed form of the previous line.

Multiple `0x9f` Extend commands can be stacked to increase the number of bytes to be taken from the previous line. For example, `0x9f 0b00001001` takes 249 bytes from the previous line, while `0x9f 0x9f 0b00001001` takes 499 bytes. On a device with a maximum sheet size of 8.5 inches (often sold as "A4" printers in some markets), only two `0x9f`'s are necessary to reach the end of the line at 600 dpi, at 8 pixels per byte.

### Miscellaneous
\* The original SPECS file from Nicolas Boichat's driver only mentions repeat+new where `BBB` is `001`. Other values have not been tested.

# Support
Captdriver does not yet support SCoA compression, but there is [ongoing work to implement support](https://github.com/agalakhov/captdriver/issues/33).

# References
Nicolas Boichat. LBP 810 and 1120 Driver [SPECS file](https://github.com/caxapyk/capt_lbp810-1120/blob/master/capt-0.1/SPECS). _Repository maintained by Alexander Sakharuk._

# See Also
**PackBits Compression**, described in detail in Section 9 of the [TIFF 6.0 Specification](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.html) (1992-06-03). SCoA appears to have been influenced by PackBits, which similarly divides the data into uncompressed and compressed regions.

**pbm - Netpbm bi-level image format**. See [The Layout](http://netpbm.sourceforge.net/doc/pbm.html).

**Mode 9 Compression** as specified in Chapter 4 Section 6.3.8 of the [Brother Printer Technical Reference Guide](https://download.brother.com/welcome/doc002907/Tech_Manual_AD.pdf) implements similar delta coding techniques on Brother printers.
* Alternate download link: [Brother HL-2132 Manuals](https://support.brother.com/g/b/manualtop.aspx?c=au&lang=en&prod=hl2132_eu_as) (click on the Download link to the Command Reference Guide for Software Developers. The manual is also linked from information pages for most other laser printer products on the Brother website.

# Acknowledgements
This document is based on findings by Nicolas Boichat and documented in the source files of the [LBP810 and 1120 driver](https://www.boichat.ch/nicolas/capt/).
