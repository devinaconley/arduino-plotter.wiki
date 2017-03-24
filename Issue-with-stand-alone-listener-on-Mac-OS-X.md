Issue with stand-alone listener on Mac OS X
---

See issue [#7](/devinaconley/arduino-plotter/issues/7)

Due to restrictions added by Gatekeeper, the new code signing feature for Mac, any exported and zipped Processing application is flagged as "damaged" and will not run by default on Mac OS X.

There are a few options to work around this:
- In terminal,
- Under ***System Preferences > Security & Privacy > General***, change the setting for *Allow applications downloaded from:* to ***Anywhere***.
- Download the source directory from this repository ( ***listener/*** ) and run/export that with Processing