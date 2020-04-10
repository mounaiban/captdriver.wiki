# Print Test Files
While a more formal test is currently under development, the
following resources are being used as a means of verifying
printer functionality:

## Complex, multi-page document
https://commons.wikimedia.org/wiki/File:Farmhouse_Drawing_Set_V-001.pdf

## Mixed vector text and graphics
Pretty much any high-quality article from [Wikipedia](https://en.wikipedia.org/wiki/Felidae),
or your favourite wiki would do.

## Multi-page text file
Use the following shell command line to generate a long text
file:
```
(TEST_C=80; TEST_R=180; for (( i=0; i<$TEST_C ; i++)); do echo -n "t "; done; echo; for (( i=0; i<$TEST_R; i++)); do echo 't'; done;) >> print.test.txt
```
> _PROTIP_: Ensure that there is an opening bracket at the beginning
> of the command and a closing bracket before the `>>`. Also check
> that you don't have any important work saved under the filename you
> are going to use! **Most shells will write to files without warning**.

Set your own values of `TEST_C` and `TEST_R` to change the number
of columns and rows. Choose to print as many pages as needed, 
but usually only the first few are needed. The lack of content in
the middle of the pages is intended to conserve ink.

# Testing Procedure
Check for completeness and correctness of printouts. Watch out for:
* Extra pages
* Misaligned content too large or too small to fit on the sheet
* Missing pages (especially near the end of the job)

Also ensure that the printer launches successive print jobs without
the need to fiddle with it, such as reconnecting or power-cycling it.
