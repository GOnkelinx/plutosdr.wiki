Digital broadcast radio (DAB and DAB+, band III, 174 - 240 MHz). Open it from **MENU > DAB+ radio**;
**Back** (top left) goes back to the transceiver. When the screen was open at switch-off it comes back at the next
start. It only receives; opening it stops a transmission of the transceiver and a crystal
measurement on a DAB transmitter ("Measurement stopped."). The radio must reach 174 - 240 MHz:
an ADALM-Pluto as it is sold starts at 325 MHz; the screen then says "This radio cannot receive
DAB (174 - 240 MHz)". Use an antenna for band III, vertical; a 2 m antenna often works too.

The bar at the top: **Back**, **Scan**, the channel list, a status line, the clock (tap it
for the [world clock](World-clock)) and **?**. The status line says what the receiver does:
"Searching...", "No DAB signal on 12A", "Choose a station", "Starting the station...", "Signal too
weak for sound", or during a scan "Searching 8B (14 of 38), 6 stations". Empty = the station
plays.

## On the screen: DAB+ radio

![On the screen: DAB+ radio](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dab.png)

| No. | What | What it does |
|---|---|---|
| **1** | &lt; Transceiver | Back to the radio. |
| **2** | Scan | Searches all channels, 1 to 3 minutes. Do this first; the stations are remembered. |
| **3** | Channel | Listen to one channel only. |
| **4** | Stations | Tap one to listen. Behind the name is its channel. |
| **5** | Picture | The picture or the logo that the station sends. Not every station has one. |
| **6** | The station | Name, ensemble, channel, kind of programme and sound quality. |
| **7** | Running text | Often the song that plays now. |
| **8** | Reception | Green is good, orange just enough, red too weak. Errors = damaged pieces of sound. |
| **9** | Pre-gain | Auto finds the gain by itself. Off = your own value. |
| **10** | Volume | The same volume as of the transceiver. |

## Stations

- **Scan** searches all 38 channels (5A to 13F), about 1 to 3 minutes; a thin bar above the list
  shows how far it is. The stations appear in the list while it searches. The key then reads
  **Stop**: it ends the scan, what was found stays. After a scan the station of before plays again,
  else the first one found. The list is remembered, also after switching off. A new scan adds
  stations and only removes one when its channel is received well without it: a moment of weak
  reception costs you no stations.
- The list on the left is sorted by name; behind the name is its channel. The station that plays
  is coloured. Without stations it says "No stations yet. Tap Scan to search all channels".
- Tap a station to listen (this also stops a scan). The tuning knob and the mouse wheel go to the
  next or the previous station.
- The channel list (5A - 13F, next to Scan): listen to one channel only. Its stations are added to
  the list; the name then reads "Channel 12A" until you choose a station.
- The last station, the pre-gain (Auto or your own value) and the volume are remembered too: the
  next time that station plays at once.

After some years stations move to another channel: then scan again.

### On the screen: DAB+ radio, scanning

![On the screen: DAB+ radio, scanning](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dab_scan.png)

| No. | What | What it does |
|---|---|---|
| **1** | Scan / Stop | Searches every DAB channel (5A-13F); Stop ends it. |
| **2** | Progress | The channel being searched and the stations found so far. |
| **3** | List | The stations found. |

## The station

- The picture (slideshow or logo, "No picture" without one), the name, the ensemble with its
  channel and frequency, the kind of programme (News, Pop Music, ...), the codec and the running
  text. Not every station sends all of it; a picture can take up to a minute.
- **Reception**: the signal-to-noise ratio, as a bar (0 - 25 dB) and as "12 dB, errors: 0". Green
  (10 dB and more) is good, orange (6 - 10 dB) is just enough, red is too weak. **errors** counts
  damaged pieces of sound since you chose the station.
- **Pre-gain**: the switch **Auto** finds the gain by itself (the slider follows it). Switch it off
  to set it yourself with the slider, for example with a strong transmitter nearby. The value in
  dB is next to it.
- **Volume**: the same volume as of the transceiver (the headset keys change it too); moving it
  ends a mute. The sound is stereo; the sound card runs at 48 kHz while this screen is open.

DAB is all or nothing: with a signal that is too weak the sound stops instead of hissing. Move the
antenna until the bar is green. The transverter settings are not used here.

## DAB in the spectrum

A tap on a DAB channel in the band plan strip (or a DAB band in **BAND**) shows it in the spectrum of the
transceiver; choose the widest view (2 MHz) with **SPECTRUM**. A DAB transmitter is no peak but a flat
block of 1.5 MHz with steep edges; in a narrower view it fills the whole picture and looks like
noise. The strip under the waterfall shows the channels (DAB 12A); most of them are empty.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
