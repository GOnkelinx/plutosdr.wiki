Settings (gear) - tab **Update**: look for a new version of the program on the update server and
install it. Nothing is ever installed without your confirmation.

## On the screen: Tab Update

![On the screen: Tab Update](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_update.png)

| No. | What | What it does |
|---|---|---|
| **1** | Check now | Is there a new version? |
| **2** | Release notes | What is new in this version and the earlier ones. |
| **3** | How often to check | The program looks by itself. It never installs by itself. |
| **4** | Update server | Leave it empty. |
| **5** | Factory settings... | Everything back to the default, after a question. A copy is kept. |

## Checking

- **Installed version**: the version that runs now. Below it: the result of the last check and when
  it was done.
- **Check now**: asks the server right away.
- **Release notes**: what is new in the installed version and in the ones before it. This works
  without the internet.
- **How often to check**: never, 1 hour, 1 day (default), 7 days or 1 month. The program then looks by
  itself. After a failed check it tries again after half an hour. With **never** it only looks when you
  tap **Check now**.
- **Update server**: the web address of the server. Empty = the standard server, shown in grey:
  https://github.com/GOnkelinx/plutosdr. The program only downloads from this address; it sends nothing about you.

## Firmware of the radio

Below the buttons: the radio in use and its firmware version. A LimeSDR also shows the version of
its gateware (FPGA) and board. An RTL-SDR has no firmware of its own. With the demo signals no
radio is shown. With several radios connected it is the one the program uses now.

This is only information: the program never changes the firmware of a radio.

## A new version

When there is a new version, the program shows it once, with the release notes. After **Later** the
**MENU** key shows "UPDATE", and the menu has a button for it. It never interrupts a transmission or
an open dialog.

## Installing

- **Install now**: downloads and installs the version shown. A bar shows the progress of both steps.
  The download can still be cancelled, the installation cannot.
- Do not switch off the Raspberry Pi meanwhile. At the end the program restarts by itself and shows
  what is new. Your settings, logs and recordings are kept.
- Parts of the system that the new version needs are installed too, so an internet connection helps.
- The program must not be transmitting.
- Every update has a digital signature. An update that does not come from the maker, or is
  damaged, is refused. An older version is never installed over a newer one.

Installing works on the Raspberry Pi, when the program was installed as a package. Elsewhere the
program only tells that there is a new version.

Before every update a copy of your settings is made. If the settings of an earlier version are in
another place, they are taken over by themselves at the first start.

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

- [Installing on a Raspberry Pi](Installing-on-a-Raspberry-Pi)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
