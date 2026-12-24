Who and where you are, the language of the program and the frequency correction of the SDR.

## On the screen: Tab Station

![On the screen: Tab Station](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_station_2.png)

| No. | What | What it does |
|---|---|---|
| **1** | Language | English or Dutch. The program restarts. |
| **2** | Callsign | Yours. Used by the CW keyer, FT8, WSPR, DATV and LoRa. |
| **3** | Position from | GPS receiver, or Manual to type it yourself. |
| **4** | Locator | In capitals, for example JO20AB. Grey while the GPS gives the position. |
| **5** | To lat/lon | Fills in latitude and longitude from the locator. |
| **6** | Latitude / longitude | In degrees; south and west negative. |
| **7** | To locator | Makes the locator from latitude and longitude. |
| **8** | In use | The position used now, and where it comes from. |

## Language

**Language**: English or Nederlands (Dutch). Every screen, dialog, message and help page is
shown in this language. After a change the program asks to restart: **Restart now** stores
the language, closes the receiver cleanly and starts the program again (a few seconds without
reception); frequency, mode and all settings are kept. **Cancel** keeps the current language.
On the Raspberry Pi the program restarts in place, so the autostart service keeps running.

## Screen rotation

Raspberry Pi only. **Screen rotation**: **Normal**, or **Upside down** for a display mounted the
other way round (for instance to have its cable at the top). The picture turns at once and the touch
screen and the mouse follow; the choice is kept and used from the next start on. A quarter turn
(portrait) is not offered: the screens are made for 800 x 480 landscape.

Under it, on a Pi touch screen: **Brightness**, **Dim when not touched**, **After** and **Dimmed brightness**.
See [Display](Settings-Display).

## Station

- **Callsign**: your callsign, up to 10 characters (stored in capitals). Used by the transmit
  apps (CW memories, FT8 / FT4, WSPR), the DATV test card and the D-STAR / DMR decoders.
- **Time zone (UTC offset)**: **Automatic (computer)** uses the clock of the computer with its
  summer time; or a fixed offset from UTC-12 to UTC+14. Used for the clock on the screen; the
  digital modes always use UTC.
- **Clocks show**: **Local time** or **UTC**, for every clock in the program. With UTC the date
  has "UTC" behind it.
- **Hours**: 24 hours, or 12 hours with am / pm. **Seconds**: with or without.
- **Date**: the order and the separators; the list shows today's date in each format. These four
  settings work at once on all screens, also on the [world clock](World-clock). Decoded messages
  and the log always keep UTC and 24 hours, as is usual in radio.

## Position

The position is used by FT8 / FT4 and WSPR, the log, the DATV test card and the world clock.

- **Position from**: **GPS receiver** or **Manual**.
- **Locator (Maidenhead)**: 4 or 6 characters, always in capitals (e.g. JO20AB). **To lat/lon**
  fills in latitude and longitude from the locator (the centre of the square).
- **Latitude / longitude (+ = N / E)**: in degrees with decimals, south and west negative.
  **To locator** makes the locator from them.
- With **GPS receiver** the fields and both buttons are grey: they show the position in use.
  Choose **Manual** to type your own position; it is kept and is also the position that is used
  when the GPS has no position.
- The line **In use** shows the position used now and where it comes from: from the GPS,
  manual, or manual because the GPS has no position.

## GPS receiver

- **GPS receiver (locator and time)**: on (default) = the program reads a GPS receiver (NMEA)
  on a serial port, never the port of the AMBE dongle. The line below shows the port, the
  position, the locator, the number of satellites and how far the computer clock is off. A
  computer without network has no correct clock: the GPS time is then used for the clock.
  Other texts on that line: **GPS off**, **Looking for a GPS receiver on the serial ports...**,
  **GPS paused while scanning**, or the port with "no position yet" and the number of satellites.
- **GPS port**: **Automatic** tries every serial port except those of an ADALM-Pluto and of Nordic
  nRF52 dongles (never a GPS), or choose one. On the Raspberry Pi the
  list also shows what is behind each port (maker, product, USB id); on Windows the name of the
  driver (e.g. Silabser0 = Silicon Labs CP210x).
- **GPS speed**: **Automatic** tries 9600, 4800, 38400 and 115200 Bd, or choose one. Many GPS
  mice use 4800 or 9600 Bd; SiRF III receivers such as the Holux M-215 use 38400 Bd.
- **GPS position: update every**: hh:mm:ss, from 00:00:05 to 24:00:00 (default 00:00:30). Only
  while the GPS has a position.
- **Manual position after no GPS data for**: hh:mm:ss (default 00:10:00). When the GPS has no
  position for this long, the manual position is used again; it returns to the GPS as soon as
  the GPS has a position.
- **Search for GPS receivers**: **Scan** pauses the GPS and tries every port at every speed
  (about 2.5 s each). Per port it shows: GPS (NMEA) with speed, fix and satellites; in use or no
  permission; SiRF binary protocol (switch the receiver to NMEA with its own tool); or no GPS
  data. When a receiver is found, the program asks to use that port and speed.

## Frequency calibration

The crystal of an SDR is never exactly right: a Pluto can be a few ppm off (at 435 MHz,
1 ppm = 435 Hz). Pluto, LimeSDR and HackRF make the receive LO, the transmit LO and the sample
rate from one crystal, so there is one **crystal correction** for receiving and transmitting. It
is in ppm; **+** means the crystal (and so the device) is too high.

- **Calibration**: where the correction comes from.
  - **Internet time (NTP)**: measured against the computer clock, which NTP keeps right.
  - **Network clock (PTP)**: measured against the computer clock while PTP on the local network
    keeps it right (Raspberry Pi only).
  - **DAB transmitter**: measured on a DAB transmitter.
  - **Manual**: you set the correction yourself.
  - **External reference**: the SDR runs on an external 10/40 MHz reference or GPSDO; no
    correction is applied anywhere, receiving or transmitting. The correction and the measure
    button disappear; the stored value is kept for when you switch back.
- **Crystal correction**: with **Manual** a slider from -50 to +50 ppm; **-** / **+** change it by
  0.1 ppm. With NTP, PTP and DAB it shows the measured value and cannot be changed by hand.
- **Start measurement** / **Stop**: every measurement ends with a question that shows the
  measured value next to the one in use: **Apply** or **Keep the old value**. Nothing changes
  without Apply. Leaving the Station tab or closing the settings stops a measurement; nothing
  is applied. Without a radio the button says **Start an SDR first**; the DAB measurement also needs
  every measuring instrument to be closed first.

### Internet time (NTP)

Counts the samples of the SDR against the computer clock. The first result comes after about
10 s; the line shows the value and its uncertainty. At least **10 minutes** are needed: a
shorter measurement cannot be applied. After 30 minutes it stops by itself and asks. The
computer clock must be synchronised (settings tab Network; wait a few minutes after starting
the Pi). Does not work with the demo source.

### Network clock (PTP)

Like NTP, but the computer clock follows a PTP master clock on the local network (precision
time protocol, IEEE 1588), which is steadier than NTP over the internet. Before it starts the
program warns: **your router (or another device on the network) must be a PTP master clock, and
its frequency must be exact (for example locked to GPS); otherwise the calibration is
completely wrong.** During the measurement NTP is off and the Raspberry Pi runs linuxptp
(software time stamps). The measurement starts when the clock follows the master within
100 µs for 10 s. No master within 2 minutes, or the master lost for 20 s during the
measurement: it stops, nothing applied. It stops by itself after 30 minutes and asks. NTP is
always switched on again afterwards (also after a crash of the program: after at most 2 hours).
Needs the package linuxptp (installed with the Pluto Radio package).

### DAB transmitter

A DAB transmitter is very exact. The program first asks to connect an antenna for DAB (band III,
174 - 240 MHz). It tunes for a few seconds to a channel found by a scan in
[DAB+ radio](DAB-radio) (the last one listened to, else the one with the most stations), waits
for the ensemble and takes the frequency offset of the receiver; that gives the crystal error to
about 0.05 ppm. The radio is silent meanwhile. Without a scan, without a signal (30 s), with an
open measuring instrument or with a radio that cannot receive band III it says so. It never
takes longer than 60 s.

### QO-100

Transmitting on QO-100 always uses the crystal correction, never the beacon. Receiving uses the
beacon calibration (settings tab [Transverter](Settings-Transverter#qo-100)), which also
covers the error of the LNB; when the crystal correction changes after a beacon calibration,
the beacon correction is adjusted with it, so the downlink stays in place.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
