Digital broadcast radio (DAB and DAB+, band III, 174 - 240 MHz). Open it from **MENU > DAB+ radio**;
**&lt; Transceiver** goes back. It only receives. The radio must reach 174 - 240 MHz: an ADALM-Pluto
as it is sold starts at 325 MHz. Use an antenna for band III, vertical; a 2 m antenna often works too.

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

- **Scan** searches all 38 channels (5A to 13F), about 1 to 3 minutes. The stations appear in the list
  while it searches. **Stop** ends it: what was found stays. The list is
  remembered, also after switching off. A new scan adds stations and only removes one when its channel
  is received well without it: a moment of weak reception costs you no stations.
- The last station, the pre-gain (Auto or your own value) and the volume are remembered too: the next
  time that station plays at once.
- Tap a station to listen. Behind the name is its channel. The tuning knob and the mouse wheel go to
  the next or the previous station.
- **Channel** (5A - 13F, next to Scan): listen to one channel only. Its stations are added to the list.

After some years stations move to another channel: then scan again.

## The station

- The picture (slideshow or logo), the name, the ensemble with its channel and frequency, the kind of
  programme, the codec and the running text. Not every station sends all of it; a picture can take
  up to a minute.
- **Reception**: the signal-to-noise ratio. Green is good, orange is just enough, red is too weak.
  **errors** counts damaged pieces of sound since you chose the station.
- **Pre-gain**: **Auto** finds the gain by itself. Switch it off to set it yourself with the slider,
  for example with a strong transmitter nearby.
- **Volume**: the same volume as of the transceiver. The sound is stereo.

DAB is all or nothing: with a signal that is too weak the sound stops instead of hissing. Move the
antenna until the bar is green. The transverter settings are not used here.

## DAB in the spectrum

A tap on a DAB channel in the band plan strip (or a DAB band in **BAND**) shows it in the spectrum of the
transceiver; choose the widest view (2 MHz) with **SPECTRUM**. A DAB transmitter is no peak but a flat
block of 1.5 MHz with steep edges; in a narrower view it fills the whole picture and looks like
noise. The strip under the waterfall shows the channels (DAB 12A); most of them are empty.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
