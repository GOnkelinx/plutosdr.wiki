Factory settings and the service log, for when something goes wrong.

## Factory settings

- **Factory settings...**: gives everything you have set its default value again, also the callsign,
  the language (English) and the keys. The program asks first and then restarts.
- The log, recordings, memory channels, band plan, DAB stations, Wi-Fi and Bluetooth connections are not touched.
- A copy of your settings is kept. While it is there, the tab has a second button: **Put my earlier
  settings back...**. What you have set since the reset is lost then.
- It does not work while transmitting or during an update.

## Service log

The program always keeps a log, so that the cause of a problem can be found afterwards: messages of
the program, what was tapped, the radio, and the sound every minute (output and microphone: level,
gaps, volume, a card that drops out, mute).

- **What goes wrong?**: describe it in a few words, and when it happens.
- **Export to a USB stick** (Raspberry Pi): put a stick in first (FAT32, exFAT, NTFS or ext4). Wait
  for "Saved", then you can take it out.
- **Export to a folder...** (PC): choose the folder.
- Export soon after the problem, preferably before switching off. Then send the file
  (pluto-service-....zip) to the maker.

In the file: the log, your settings (as settings.ini), the band plan (as bandplan.txt), a copy of the database
(pluto_radio.db, without passwords, keys, the logbook and licence documents; locator and position coarse), what the tab About shows (versions, system, memory,
and all connected devices) and the messages of the system.
It is compressed and has a password that the maker knows (kept with your settings in the database, table update_cfg). Passwords, decoder keys, names of
networks in what you tapped, hardware addresses and your exact locator are left out; your callsign
is in it. It is never sent by itself.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
