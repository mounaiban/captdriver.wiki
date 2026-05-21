# List of CAPT-only Printers
The following Canon laser printers are believed to support CAPT only, and are not supported by the drivers included with CUPS. Captdriver aims to enable CUPS to support these printers.

All devices on this list have a USB Vendor ID of `0x04a9`.

Model|USB Product ID|Features
|--|--|--|
[LBP810](https://www.canon-europe.com/support/consumer/products/printers/laser/lbp-series/lbp-810.html?type=specifications)|260a|🔺
[LBP1120](https://www.canon-europe.com/support/consumer/products/printers/laser/lbp-series/laser-shot-lbp1120.html?type=specifications)|262b|🔺
[LBP1210](https://www.canon-europe.com/support/consumer/products/printers/laser/lbp-series/laser-shot-lbp1210.html?type=specifications)|2617|⚡🔺
[LBP2900](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp2900.html?type=specifications)|2676|
[LBP3000](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp3000.html?type=specifications)|266a|
[LBP3010/LBP3018/LBP3050](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp3010.html?type=specifications)|26da|
[LBP3100/LBP3108/LBP3150](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp3100.html?type=specifications)|26db|
[LBP3200](https://www.canon-europe.com/support/consumer/products/printers/laser/lbp-series/laser-shot-lbp3200.html?type=specifications)|2636|🔺
[LBP3210](https://www.manualslib.com/manual/457739/Canon-Laser-Shot-Lbp3210.html?page=266#manual)|2657|
[LBP3300](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp3300.html?type=specifications)|267e|🔃⚡📤
[LBP3310](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp3310.html?type=specifications)|26b9|🔃⚡📤
[LBP3500](https://asia.canon/en/support/LASER%20SHOT%20LBP3500/model)|268b|🔃📄
[LBP3600](https://canon.manymanuals.com/copiers/laser-shot-lbp-3600/users-guide-17045/448)|2654|🔃⚡📤📄
[LBP5000](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp5000.html?type=specifications)|2679|🔵🟣🟡⚡📤
[LBP5050](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp5050.html?type=specifications)|26ba|🔵🟣🟡📤
[LBP5100](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp5100.html?type=specifications)|26a4|🔵🟣🟡🔃⚡📤
[LBP5200](https://asia.canon/en/support/6200138900?model=LBP5200)|266e|🔵🟣🟡⚡📤
[LBP5300](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp5300.html?type=specifications)|26a1|🔵🟣🟡🔃⚡📤
[LBP6000](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp6000.html?type=drivers&language=EN&os=all)|271a|
[LBP6020](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp6020.html?type=specifications)|2771|
[LBP6200](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp6200d.html?type=drivers&os=all)|271b|
[LBP6300dn](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp6300dn.html?type=specifications)|26ff|🔃⚡📤
[LBP7010C/7018C](https://en.canon-cna.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp7010c.html?type=specifications)|271c|🔵🟣🟡
[LBP7200C](https://www.canon-europe.com/support/consumer/products/printers/i-sensys/lbp-series/i-sensys-lbp7200cdn.html?type=specifications)|26f1|🔵🟣🟡🔃⚡📤
[LBP9100C](https://asia.canon/en/support/LASER%20SHOT%20LBP9100Cdn/model)|26ea|🔵🟣🟡🔃⚡📤📄

## Features
🔵🟣🟡 Full Colour Printing

🔃 2-Sided Printing (optional or standard)

⚡ Ethernet Card Support or Built-in Ethernet

🔺 Uses CAPT 1.0 protocol with SCoA Compression

📤 Optional Paper Tray Support (using Canon PF trays)

📄 A3-sized printing

# Notes
'B' printers (not in list) appear to be functionally identical to their non-B counterparts. These printers have a black exterior instead of the usual white.

LBP800, LBP810, LBP1120, LBP1210 and LBP3200 require SCoA and CAPT 1.0 support that is not currently implemented in captdriver. Please use the [captppd](https://github.com/darkvision77/captppd) driver instead for now.

# Resources / Further Reading
The USB ID Repository - Canon Inc. https://usb-ids.gowdy.us/read/UD/04a9 Accessed 2022-04-07