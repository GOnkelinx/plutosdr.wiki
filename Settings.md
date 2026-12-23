Open the settings with **MENU > Settings** (also from the instrument screens). The settings
fill the whole screen; the tab bar at the top scrolls sideways when not all tabs fit.

- **?** opens the help page of the tab that is shown.
- **Close** saves the settings and closes the dialog (**Esc** on a keyboard does the same).
  Settings are also saved every 10 s while something changed and when the program ends.
- Most settings act at once. The callsign and locator are handed to a decoder when it starts:
  the running decoder is started again when the dialog closes.
- The settings of the decoders, the CW keyer, FT8/FT4 and the WSPR beacon are not here: they are
  in the side panel of that mode, page **Settings**. The squelch and CTCSS are on the main screen
  (**SQL**), the IQ recorder has its own screen.
- Leaving the tab Station or closing the settings stops a running frequency calibration.
- What happens in the tabs Network and Bluetooth (names of networks and devices) is kept out of the
  [service log](Service#service-log).

## On the screen: The settings window

![On the screen: The settings window](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_station.png)

| No. | What | What it does |
|---|---|---|
| **1** | ? | Help of the tab you see. |
| **2** | Close | Closes and saves. Every change counts at once. |
| **3** | Tabs | Station, Transmit, Receive, Controls, Keyboard, Network, Bluetooth, Transverter, Update, Backups, Service, Test, Tasks, About. |
| **4** | Arrow | More tabs. |
| **5** | Scroll bar | There is more below: drag the page or the bar. |

## Tabs

An arrow at the left or right end of the tab bar means that there are more tabs on that side: tap it,
swipe the bar, or swipe the page to go to the next tab.


- [Station: language, callsign, location, time zone, frequency calibration](Settings-Station)
- [Transmit: permission, timeout, repeater shift, microphone, voice, voice memories](Settings-Transmit)
- [Receive: spectrum and waterfall, band plan, noise blanker, noise reduction, notch, RTL-SDR, S-meter](Settings-Receive)
- [Controls: tuning knobs and buttons, network control (rigctld), fan](Settings-Controls)
- [Keyboard: USB keyboard and on-screen keyboard layout](Settings-Keyboard)
- [Network: address, Wi-Fi, network time (Raspberry Pi)](Settings-Network)
- [Bluetooth: headsets (Raspberry Pi)](Settings-Bluetooth)
- [Transverter: converters, LNB, QO-100](Settings-Transverter)
- [Update: new version of the program, SDR firmware (Pluto, HackRF, LimeSDR), how often to check](Settings-Update)
- [Backups: the settings database](Transceiver#backups)
- [Service: factory settings, service log for the maker](Service)
- [Test: check what is connected](Settings-Test)
- [Tasks: processor, memory, threads and processes](Tasks)
- [About: program, licence, SBOM](About-the-program)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
