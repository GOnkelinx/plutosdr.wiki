Settings (gear) - tab **Update**, in three parts:

- **Program (app)**: look for a new version of the program on the update server and install it.
- **SDR firmware**: the firmware of the connected radios (Pluto, HackRF, LimeSDR, RTL-SDR) and newer
  firmware, see [SDR firmware](SDR-firmware).
- **How often to check**: for both.

Nothing is ever installed or written without your confirmation.

**Check for updates** (at the top): asks the update server for a new version of the program and GitHub
for new firmware of the connected SDRs, both at once.

## On the screen: Tab Update

![On the screen: Tab Update](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_update.png)

| No. | What | What it does |
|---|---|---|
| **1** | Check now | Is there a new version? |
| **2** | Release notes | What is new in this version and the earlier ones. |
| **3** | How often to check | The program looks by itself. It never installs by itself. |
| **4** | Update server | Leave it empty. |
| **5** | Factory settings... | Everything back to the default, after a question. A copy is kept. |

## Program (app)

- **Installed version**: the version that runs now. Below it: the result of the last check (**This is
  the newest version.**, **New version:** with its size, **Not checked yet since the start.**, or what
  went wrong) and when it was done.
- **Release notes and install...** (green, only when there is a new version): opens the window of the
  new version (see [Installing](Settings-Update#installing)).
- **Release notes**: what is new in the installed version and in the ones before it. This works
  without the internet.
- **Update server**: the web address of the server. Empty = the standard server, shown in grey:
  https://github.com/GOnkelinx/plutosdr. The program only downloads from this address; it sends nothing about you.

## SDR firmware

Every connected radio with the firmware it runs and whether there is newer firmware. A tap on a row (or
its button) opens its window: see [SDR firmware](SDR-firmware).

## How often to check

**Look for updates**: never, 1 hour, 1 day (default), 7 days or 1 month. The program then looks by itself,
for a new version of the program and for new firmware of the SDRs. After a failed check it tries again
after half an hour. With **never** it only looks when you tap **Check for updates**.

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

## When it fails

- "Fill in the address of the update server first.": this computer knows no update server; type its
  address in **Update server**.
- "The update server does not answer, or has no update for this system.": check the internet
  connection (tab [Test](Settings-Test#the-other-lines), line Internet).
- "The signature is wrong: this update does not come from the maker. Not installed." / "The downloaded
  file is damaged. Try again." / "The download was interrupted. Try again." / "The update server sent
  something unreadable.": nothing was installed; try again later.
- "Not enough free space on the SD card.": remove recordings or other files first.
- "Installing failed; the present version stays in use.": the program keeps working as before.
  Export the [service log](Service#service-log) and send it to the maker.

Before every update a copy of your settings is made. If the settings of an earlier version are in
another place, they are taken over by themselves at the first start.


Factory settings and the service log are in the tab [Service](Service).

- [Installing on a Raspberry Pi](Installing-on-a-Raspberry-Pi)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
