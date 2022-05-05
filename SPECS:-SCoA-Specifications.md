> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some ads) is a compression codec which makes use of Run-Length Encoding (RLE) and Delta Encoding. The codec is highly aimed at compressing bi-level (1-bit) rasters. Input data is split up into lines representing pixel rows. Line widths are rounded to the nearest multiple of eight, thus line widths can be measured in bytes.

Repeated bytes are encoded as a single byte and a repeat count. "Key" lines encode an entire line, while "delta" lines only encode changes from the previous line.

A line buffer holds a single decompressed line. The line buffer is copied to the output at the end of the line, and the contents of the line buffer are left intact. The line buffer need not be fully overwritten when decoding subsequent lines, partial overwrites of the buffer are used as a form of delta encoding.

# Opcodes
| Command | Opcode (bits) | Param A | Param B | Operand A | Operand B | Illustration |
| -- | -- | -- | -- | -- | -- | -- |
| Copy | `0b00` |  bytes to copy (uint3_t) | `0` | uncompressed bytes | -- | `0b00aaa000` :a: |
| Repeat | `0b01` | reps (uint3_t) | `0` | single repeated byte | -- | `0b01aaa000` :a: |
| Extend Seek and Copy command (by 248 bytes) | `0x9f` | -- | -- | Any Seek and Copy command below or another `0x9f` | -- | `0b10011111` :a: |
| Seek and Copy | `0b00001` | number of bytes in line buffer to skip (uint3_t) | `0` | single uncompressed byte | -- | `0b00001aaa` :a: |
| Repeat and Copy | `0b11` | reps (uint3_t) | bytes to copy (uint3_t) | single repeated byte | uncompressed bytes to copy | `0b11aaabbb` :a: :b: |
| Enter long Copy or Repeat command | `0b101` | length/reps (higher 5 bits) | -- | Long command | -- | `0b101aaaaa` :a: |
| Long Copy | `0b11` (only as operand of 'Enter long command') | bytes to copy (lower 3 bits) | `0` | uncompressed bytes to copy | -- | `0b11aaa000` :a: |
| Long Repeat | `0b10` (only as operand of 'Enter long command') | reps (lower 3 bits) | - | single repeated byte | uncompressed bytes to copy | `0b10aaa000` :a: |
| Long Repeat and Short Copy | `0b00` (only as operand of 'Enter long command') | reps (lower 3 bits) | bytes to copy (uint3_t) | single repeated byte | uncompressed bytes to copy | `0b00aaabbb` :a: :b:\* |
| Enter long Seek command | `0b100` | number of bytes in line buffer to skip (higher 5 bits) | -- | Long seek command | -- | `0b100aaaaa` :a: |
| Long Seek and Copy | `0b00001` (only as operand of 'Enter long seek command') | bytes to copy (lower 3 bits) | -- | single uncompressed byte | -- | `0b00001aaa` :a: |
| End of Line, copy line buffer to output | `0x41` | -- | -- | -- | -- | `0b01000001`
| End Operation/End of Page | `0x42` | -- | -- | -- | -- | `0b01000010`

> Don't judge me, `uint3_t` and `uint5_t` is the best C-esque name I can think of! :sweat_smile: 

## Notes

### Line Buffer
The initial state of the buffer is currently unknown. For now, it is advisable to avoid using skip and copy opcodes for the first line.

It is not completely known when line buffer sizes are rounded up or down from the original uncompressed raster.

An End-of-Line resets the line buffer pointer to zero (the leftmost byte).

If the line buffer pointer reaches the end of the buffer, a `0x41` is implied, and the line buffer pointer returns to zero. It is not known what happens to data that run *past* the end; the Canon encoder in `captfilter` is careful to ensure that uncompressed lines are the same size as the line buffer or smaller.

### Seek and Copy
Seek-and-Copy operations move the line buffer pointer and skipped bytes are left unchanged. Only the byte at the destination is overwritten. These are used to implement delta encoding.

The line buffer pointer lands on the position immediately after the skipped bytes. For example, the opcode `0b00001011` moves the pointer to the fourth byte after the current position.

Multiple `0x9f` Extend commands can be stacked to seek further down the line buffer. For example, `0x9f 0b00001001` skips 249 bytes and `0x9f 0x9f 0b00001001` skips 499 bytes. On a device with a maximum sheet size of 8.5 inches (such devices are sold as "A4" printers in many countries), only two `0x9f`'s are necessary to reach the end of the line at 600 dpi, at 8 pixels per byte.

### Miscellaneous
\* The original SPECS file from Nicolas Boichat's driver only mentions Long repeat with short copy where `bbb` is `001`. Other values have not been tested.

The opcode for "Copy one byte" and "Skip zero bytes" are coincidentally `0b00001000`. Both opcodes have the same effect. This is speculated to be a deliberate decision to minimise redundant or ambiguous opcodes.

# Support
Captdriver does not yet support SCoA compression, but there is [ongoing work to implement support](https://github.com/agalakhov/captdriver/issues/33).

# References
Nicolas Boichat. LBP 810 and 1120 Driver [SPECS file](https://github.com/caxapyk/capt_lbp810-1120/blob/master/capt-0.1/SPECS). _Repository maintained by Alexander Sakharuk._

# Acknowledgements
This document is based on findings by Nicolas Boichat and documented in the source files of the [LBP810 and 1120 driver](https://www.boichat.ch/nicolas/capt/).
