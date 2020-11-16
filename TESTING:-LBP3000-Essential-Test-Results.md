# LBP3000 Test Suite Results

Last Run: 2020-11-16

Captdriver Version: [`mounaiban/0.1.4-pr/711d4a5`](https://github.com/mounaiban/captdriver/commit/711d4a56c57e2dde5cfbb166f036192a5913413c)

## Essential Tests

#### Document Coverage Test
For each of the documents sizes in the Document Test Kit, print two successive
pages.

|Test | Sizes Passed | Sizes Failed | Comments |
|-----|--------------|--------------|----------|
|Page contents are centered on the page with 1mm precision | A4 | US Letter | Page borders on long sides too narrow on US Letter in LibreOffice 6.1.5.2 |
|All contents are visible on page | A4, US Letter | | |
|Only two pages printed | A4, US Letter | | |

#### Toner Save Mode Toggling Test

Print a single page from the Document Test Kit with Toner Save switched on,
repeat with it switched off. Alternatively, toggle Toner Save when performing
other tests, and observe the print results.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|Printout is lighter when Toner Save is on| PASS | |
|Darkness returns to normal when Toner Save is off| PASS | |

Please also report unexpected problems and difficulties.

#### Minimum Print Speed Test

Observe the delay between pages, if any, when performing other multi-page tests.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|No pause between pages, or pause is no more than 0.5 seconds| PASS | Tested on A4, printing is slower than full speed |

For failed tests, please also report the sheet size used.

#### Envelope Coverage Test
For each of the documents in the Standard Envelope Kit, print the single page.
This test may be performed on actual envelopes or unfolded paper cut down to
the test sizes.

|Test | Sizes Passed | Sizes Failed | Comments |
|-----|--------------|--------------|----------|
|Page contents are centred on the page with 1mm precision | | | |
|All contents are visible on page | | | |
|Only one page printed | | | |

#### Multi-page Document Test
Choose one size from the Document Test Kit most commonly used size in your
region. Print all pages, or a selection of the pages. Optionally repeat the
test with different page sizes.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|All selected pages printed only | PASS | A4 |
|Pages printed in correct order | PASS | A4 |
|No extra pages printed | PASS | A4 |
|Printer does not stop indefinitely between pages | PASS | A4 |

Please also report the document size used in the test.
  
#### Single-page Document Test
For each size in the Document Test Kit, select and print one page.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|Selected page printed only | PASS | US Letter |
|No extra pages printed | PASS | US Letter |
|Printer does not stop indefinitely between pages | PASS | US Letter |

Please also report the document size used in the test.

#### Multiple Job Test
Choose one size from the Document Test kit, preferably the most commonly used
in your region. Start a print job of one or more pages, then start another 
after the first job finishes. Repeat seven (7) times.

Successful completion of any other test, without having to restarting the printer
or perform any other extra procedure before the test commenced, also counts as a 
successful job, so this test is exempted if seven other tests have passed.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|Seven (7) jobs launched in a row without additional user intervention | PASS | | A4, US Letter |
|All selected pages printed only | PASS | A4, US Letter |
|No extra pages printed | PASS | A4, US Letter |

Please also report the document size used in the test.

#### Cancel Test
Begin printing one or more pages any of the Document Test Kit, but cancel the job at
different stages. Start another single-page job shortly afterwards, without
doing anything else to the printer besides reloading paper.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|Print after cancelling before printer has begun printing| PASS | A4 |
|Print after cancelling when printer was printing a page| PASS | A4 |
|Print after cancelling when paper was out| PASS | A4 |
|Page contents correctly aligned all printed pages| PASS | A4 |

Please also report the document size used in the test.

#### Out of Paper Resume Test
Print two or more pages from the Document Test Kit. Trigger an out-of-paper
event, and attempt to resume the print job.

|Test | Pass/Fail | Comments |
|-----|-----------|----------|
|Continue print job after paper runs out during a job| PASS | Tested on US Letter, Button LED does not blink on last page |
|Continue print job after starting without paper| PASS | A4 |
|Selected pages printed only| PASS | US Letter |
|Page contents correctly aligned on printed pages| PASS | US Letter |

Please also report the document size used in the test, and any anomalies such as
extra and missing pages.

#### Tests for Duplex-Capable Printers
This printer does not support duplexing; these tests are not applicable

#### Tests for Colour Printers
This is a black-and-white printer; these tests are not applicable

