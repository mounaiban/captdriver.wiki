> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some ads) is a compression codec which makes use of Run-Length Encoding (RLE) and Delta Encoding. The codec is highly aimed at compressing bi-level (1-bit) rasters. Input data is split up into lines representing pixel rows. Line widths are rounded to the nearest multiple of eight, thus line widths can be measured in bytes.

Repeated bytes are encoded as a single byte and a repeat count. "Key" lines encode an entire line, while "delta" lines only encode changes from the previous line.

A line buffer holds a single decompressed line. The line buffer is copied to the output at the end of the line, and the contents of the line buffer are left intact. The line buffer need not be fully overwritten when decoding subsequent lines, partial overwrites of the buffer are used as a form of delta encoding.

# Opcodes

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
Control opcodes affect the decompressor's behaviour and are shown in base-16 (`0x`). These commands have no arguments.

## Opcode Table
> Please note that the opcodes have not yet been thoroughly verified, and may be subject to frequent changes.

| Opcode | Name (suggested) | Canonical Name (TBC) | Comment |
|--|--|--|--|
| `0b01BBBAAA` `X` | old + repeat | `CopyThenRepeat` | A (1-7) bytes from previous line then B (1-7) repeated bytes. |
| `0b00BBBAAA` `X0..Xn` | old + new | `CopyThenRaw` | A (1-7) bytes from previous line then B (1-7) uncompressed bytes. |
| `0x9f` | extend_old_Long | `Extend` | Add 248 to the old byte count for old_Long+new and old_Long+repeat commands |
| `0b100AAAAA` `0b00BBBAAA` `X0..Xn` | old_Long + new | `CopyThenRawLong` | A (8-255) bytes from previous line then B (1-7) uncompressed bytes. |
| `0b100AAAAA` `0b10BBBAAA` `X` | old_Long + repeat | `CopyThenRepeatLong` | A (8-255) bytes from previous line then B (1-7) repeated bytes |
| `0b01AAA000` `X` | repeat | `RepeatX` | A (1-7) repeated bytes. Could be "zero old + repeat" bytes. |
| `0b11AAABBB` `X` `Y0..Yn` | repeat + new | `RepeatThenRaw` | A (1-7) repeated bytes, then B (1-7) uncompressed bytes |
| `0b101AAAAA` `0b10AAA000` `X`| repeat_Long | `RepeatXLong` | A (8-255) repeated bytes only
| `0b101AAAAA` `0b00AAABBB` `X` `Y0..Yn` | repeat_Long + new | `RepeatThenRawLong` | A (8-255) repeated bytes, then B (1-7) uncompressed bytes\* |
| `0b101AAAAA` `0b11AAA000` `X0..Xn`  | new_Long | `CopyLong` | A (8-255) uncompressed bytes only. |
| `0x40` | NOP | `NOP` | Dummy non-op. Not seen during tests but  |
| `0x41` | EOL | `EOL` | End of line. Dump line buffer to output, return line buffer pointer to zero. |
| `0x42` | EOP | `EOP` | End of page/picture. Don't decompress anything past this point. |

## Notes

### Opcode Names
Canonical names were taken from a [disassembly of the `captfilter` command](https://github.com/agalakhov/captdriver/issues/33#issuecomment-1098299951) from the original Canon driver. `Copy` is generally defined as "copy from the previous line", except for `CopyLong`, which seems to mean "copy from input uncompressed". 

### Line Buffer
The initial state of the buffer is currently unknown. For now, it is advisable to avoid using skip and copy opcodes for the first line.

It is not completely known when line buffer sizes are rounded up or down from the original uncompressed raster.

An End-of-Line resets the line buffer pointer to zero (the leftmost byte).

If the line buffer pointer reaches the end of the buffer, a `0x41` is implied, and the line buffer pointer returns to zero. It is not known what happens to data that run *past* the end; the Canon encoder in `captfilter` is careful to ensure that uncompressed lines are the same size as the line buffer or smaller.

### Old Bytes
Old Byte operations move the line buffer pointer and skipped bytes are left unchanged. Only the byte at the destination is overwritten. These are used to implement delta encoding.

The line buffer pointer lands on the position immediately after the skipped bytes. For example, the opcode `0b00001011` moves the pointer to the fourth byte after the current position.

Multiple `0x9f` Extend commands can be stacked to seek further down the line buffer. For example, `0x9f 0b00001001` skips 249 bytes and `0x9f 0x9f 0b00001001` skips 499 bytes. On a device with a maximum sheet size of 8.5 inches (such devices are sold as "A4" printers in many countries), only two `0x9f`'s are necessary to reach the end of the line at 600 dpi, at 8 pixels per byte.

### Miscellaneous
\* The original SPECS file from Nicolas Boichat's driver only mentions repeat_Long+new where `BBB` is `001`. Other values have not been tested.

The opcode for "Copy one byte" and "Skip zero bytes" are coincidentally `0b00001000`. Both opcodes have the same effect. This is speculated to be a deliberate decision to minimise redundant or ambiguous opcodes.

# Support
Captdriver does not yet support SCoA compression, but there is [ongoing work to implement support](https://github.com/agalakhov/captdriver/issues/33).

# References
Nicolas Boichat. LBP 810 and 1120 Driver [SPECS file](https://github.com/caxapyk/capt_lbp810-1120/blob/master/capt-0.1/SPECS). _Repository maintained by Alexander Sakharuk._

# Acknowledgements
This document is based on findings by Nicolas Boichat and documented in the source files of the [LBP810 and 1120 driver](https://www.boichat.ch/nicolas/capt/).
