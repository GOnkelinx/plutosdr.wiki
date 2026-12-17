Who and where you are, the language of the program and the frequency correction of the SDR.

## On the screen: Tab Station

![On the screen: Tab Station](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_station_2.png)

| No. | What | What it does |
|---|---|---|
| **1** | Language | English or Dutch. The program restarts. |
| **2** | Callsign | Yours. Used by the CW keyer, FT8, WSPR, DATV and LoRa. |
| **3** | Locator | Your location, for example JO20ab. A GPS fills it in by itself. |
| **4** | Time zone | Automatic is usually right. |
| **5** | Clocks show | Local time or UTC. |

## Language

**Language**: English or Nederlands (Dutch). Every screen, dialog, message and help page is
shown in this language. After a change the program asks to restart: **Restart now** stores
the language, closes the receiver cleanly and starts the program again (a few seconds without
reception); frequency, mode and all settings are kept. **Cancel** keeps the current language.
On the Raspberry Pi the program restarts in place, so the autostart service keeps running.

## Station

- **Callsign**: your callsign, up to 10 characters (stored in capitals). Used by the transmit
  apps (CW memories, FT8 / FT4, WSPR), the DATV test card and the D-STAR / DMR decoders.
- **Locator (Maidenhead)**: 4 or 6 characters, e.g. JO20ab. With a GPS position the locator
  follows the GPS by itself.
- **Time zone (UTC offset)**: **Automatic (computer)** uses the clock of the computer with its
  summer time; or a fixed offset from UTC-12 to UTC+14. Used for the clock on the screen; the
  digital modes always use UTC.
- **Clocks show**: **Local time** or **UTC**, for every clock in the program. With UTC the date
  has "UTC" behind it.
- **Hours**: 24 hours, or 12 hours with am / pm. **Seconds**: with or without.
- **Date**: the order and the separators; the list shows today's date in each format. These four
  settings work at once on all screens, also on the [world clock](World-clock). Decoded messages
  and the log always keep UTC and 24 hours, as is usual in radio.
- **GPS receiver (locator and time)**: on (default) = the program looks for a GPS mouse (NMEA)
  on the serial ports, except the port of the AMBE dongle. The line below shows the port, the
  position, the locator, the number of satellites and how far the computer clock is off. A
  computer without network has no correct clock: the GPS time is then used for the clock.

## Frequency calibration

The crystal of an SDR is never exactly right: a Pluto can be a few ppm off (at 435 MHz,
1 ppm = 435 Hz). The correction is in ppm; **+** means the device is too high.

- **Receive correction** and **Transmit correction**: -50 to +50 ppm in steps of 0.1 ppm.
  Drag the slider, or tap **-** / **+** for one step of 0.1 ppm. Default 0.
- **Measure against internet time (NTP)**: **Start measurement** counts the samples of the
  SDR against the computer clock, which NTP keeps right (settings tab Network). With Pluto,
  LimeSDR and RTL-SDR the sample rate and the LO come from the same crystal, so this gives
  the frequency error. A first result comes after about 10 s; the longer it runs, the more
  accurate (10 minutes usually gives better than 0.2 ppm). **Stop and apply** puts the
  measured value in both corrections. It does not work with the demo source, and the
  computer clock must be synchronised (wait a few minutes after starting the Pi).

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
