# The Case of the Working LBP 3000 in Xubuntu 18.04.1 with CUPS 2.2.7

In order to print successfully, these steps must be performed in sequence:

1. Start the print job from any application. The printer may actually _not_ respond yet.

    * If this is your first print job since you turned on or connected the printer, 
      the job might print right away, but not subsequent jobs.

2. Disconnect or power-cycle the printer. This causes the printer to report a `CAPT: 
   Bad reply from printer` error. The print job will be automatically held. The printer
   should _not_ be paused and still be open to processing jobs.

3. Release (or resume) the print job. Your documents should happily print at this point.

4. Goto step 1 for each new print job.

I think CUPS 2.2.7 is the only version where this trick is possible. On earlier or later versions, CUPS simply behaves differently and pauses the printer, causing this workaround to fail.

