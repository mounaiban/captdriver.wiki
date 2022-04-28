> This page is about the codec used by CAPT printers made up to the mid-2000s.
> For information on the distinct Hi-SCoA compression codec, please see part 1.4 and 3 of the [SPECS](https://github.com/agalakhov/captdriver/blob/master/SPECS) file in the tree.

# Overview
SCoA (expanded to _Smart Compression Architecture_ in some ads) is a compression codec which makes use of Run-Length Encoding (RLE) and Delta Encoding. The codec is highly aimed at compressing images; input data is split up into lines. "Key" lines encode the entire line in RLE form, while "delta" lines encode changes from the previous line.

A line buffer keeps track of the changes between lines, and is flushed at the end of a line.

# Opcodes
| Command | Opcode (bits) | Param A | Param B | Operand A | Operand B | Illustration |
| -- | -- | -- | -- | -- | -- | -- |
| Copy | `0b00` |  bytes to copy (uint3_t) | `0` | uncompressed bytes | -- | `00aaa000` :a: |
| Repeat | `0b01` | reps (uint3_t) | `0` | single repeated byte | -- | `01aaa000` :a: |
| Extend Seek and Copy command (by 256 bytes) | `0x9f` | -- | -- | Any Seek command below | -- | `0b10011111` :a: |
| Seek and Copy | `0b00001` | number of bytes in line buffer to skip (uint3_t) | `0` | single uncompressed byte | -- | `0b00001aaa` :a: |
| Repeat and Copy | `0b11` | reps (uint3_t) | bytes to copy (uint3_t) | single repeated byte | uncompressed bytes to copy | `11aaabbb` :a: :b: |
| Enter long Copy or Repeat command | `0b101` | length/reps (higher 5 bits) | -- | Long command | -- | `101aaaaa` :a: |
| Long Copy | `0b11` (only as operand of 'Enter long command') | bytes to copy (lower 3 bits) | `0` | uncompressed bytes to copy | -- | `11aaa000` :a: |
| Long Repeat | `0b10` (only as operand of 'Enter long command') | reps (lower 3 bits) | - | single repeated byte | uncompressed bytes to copy | `10aaa000` :a: |
| Long Repeat and Short Copy | `0b00` (only as operand of 'Enter long command') | reps (lower 3 bits) | bytes to copy (uint3_t) | single repeated byte | uncompressed bytes to copy | `00aaabbb` :a: :b:\* |
| Enter long Seek command | `0b100` | number of bytes in line buffer to skip (higher 5 bits) | -- | Long seek command | -- | `0b100aaaaa` :a: |
| Long Seek and Copy | `0b00001` (only as operand of 'Enter long seek command') | bytes to copy (lower 3 bits) | -- | single uncompressed byte | -- | `0b00001aaa` :a: |
| End of Line, copy line buffer to output\** | `0x41` | -- | -- | -- | -- | `01000001`

Seek-and-Copy operations leaves skipped bytes unchanged.

\* SPECS only mentions Long repeat with short copy where `bbb` is `001`. Other values have not been tested.

\** An End-of-Line resets the line buffer pointer to zero (the leftmost byte)

> Don't judge me, `uint3_t` and `uint5_t` is the best C-esque name I can think of! :sweat_smile: 

# Support
Captdriver does not yet support SCoA compression, but there is [ongoing work to implement support](https://github.com/agalakhov/captdriver/issues/33).

# References
Nicolas Boichat. LBP 810 and 1120 Driver [SPECS file](https://github.com/caxapyk/capt_lbp810-1120/blob/master/capt-0.1/SPECS). _Repository maintained by Alexander Sakharuk._

# Acknowledgements
This document is based on findings by Nicolas Boichat and documented in the source files of the [LBP810 and 1120 driver](https://www.boichat.ch/nicolas/capt/).
