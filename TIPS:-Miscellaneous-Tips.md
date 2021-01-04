# CUPS Debug Logging
Debug logging causes additional messages to be written to the CUPS error logs
(usually in the ``/var/cups/error_log*`` directory). These messages are often
important in diagnosing problems and bugs in Captdriver.

To switch on debug logging, run:
```
cupsctl --debug-logging
```

To switch it off, run:
```
cupsctl --no-debug-logging
```
There may be a delay when running these commands. If any of the commands
fail with a Connection reset by peer error, try repeating the command after
waiting a few seconds.

The ``cupsctl`` command should be available on systems where the CUPS
development packages have been installed. The binary is usually found in
``/usr/sbin/``.

