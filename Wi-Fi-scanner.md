Shows the Wi-Fi networks around you and which channels they use, like a Wi-Fi analyser app on a phone:
useful to pick a quiet channel for your own access point. The list comes from the computer's own Wi-Fi
adapter (on the Raspberry Pi its built-in Wi-Fi); optionally the SDR sweeps the band as well and shows
everything that transmits there, also what is not Wi-Fi. It only receives.

## On the screen: Wi-Fi scanner (channel view; this PC has no Wi-Fi adapter)

![On the screen: Wi-Fi scanner (channel view; this PC has no Wi-Fi adapter)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_instr_wifi.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status line | How many networks per band, the least used channel, or why nothing is scanned. |
| **2** | Channels | Every network as a hill over its channels, height = signal. The coloured zones say good / fair / weak; Busy below = how full each channel is. Tap a network for its details. |
| **3** | Networks | The list: name, channel, band and width, signal, security. |
| **4** | 2.4 / 5 / 6 GHz | The channel view of one band. |
| **5** | History | The signal of every network over the last minutes. |
| **6** | Scan now | Scan once more straight away. |
| **7** | Auto scan | On: scans again by itself every few seconds. |
| **8** | SDR spectrum | On: the radio's own spectrum of the band under the channels (radios that reach 2.4 / 5 GHz). |

## Views

- **Networks**: a table with every access point: network name (**SSID**; `(hidden)` when it does not
  send one, `*` = the network this computer uses), **channel**, band and channel width (a `?` after the
  width: the adapter does not report it and 20 MHz is assumed; the Pi's built-in Wi-Fi never reports it),
  **signal** in dBm, **security** (`open` = no password) and the **BSSID** (hardware address of the access
  point). **Sort** orders by signal or by channel. Tap a row to see that network in its band's chart.
- **2.4 GHz**, **5 GHz**, **6 GHz**: a chart of the band with the channel numbers below and the signal
  level (dBm) up the side; the scale follows the strongest network. Every network is a filled bell over
  the channels it occupies, as high as its signal, with its name above it (names move up, with a thin line
  to their bell, instead of covering each other); each network has its own colour and the one this
  computer uses has the Wi-Fi sign. The background shows the quality of a signal: **excellent** (above
  -50 dBm), **good** (-50 to -67), **fair** (-67 to -80) and **weak** (below -80). In 2.4 GHz the channels overlap: only
  1, 6 and 11 (and 13 in Europe) are free of each other. In 5 GHz the shaded channels (52-144) need radar
  detection (DFS): an access point may have to leave them.
- **Busy** bar under the chart: per channel the number of networks above -85 dBm that overlap it, green
  (none), yellow-green (1), orange (2) or red (3 or more). The least used channel has a white frame and a
  tick.
- **Tap** a bell or a name: a box with the network's name, BSSID, channel and width, signal (dBm and %),
  security and whether this computer is connected to it; the other networks fade. Tap it again, the box
  or an empty spot to close it.
- **History**: the signal of every network over the last 5 minutes, one point per scan (with **Auto
  scan** every 10 seconds), each in its own colour with its name at the right end. Handy to find a
  better place for an antenna or an access point: move it and watch the line. Tap a line or a name for
  its details. The history is kept only while the scanner is open and is never stored.
- The info line counts the networks per band and, in a band chart, names the **least used channel**
  for a new network (2.4 GHz: 1, 6, 11 or 13; 5 GHz: a channel without radar detection), weighted by
  the signal of the networks that overlap it.

## Keys

- **Networks**, **2.4 GHz**, **5 GHz**, **6 GHz**, **History**: the views above (the lit key is
  the view shown). A band chart without networks says **No networks in this band**.
- **Scan now**: asks the adapter for a new scan (takes a few seconds).
- **Auto scan**: a new scan every 10 seconds (on by default). While a scan runs the info line
  says **scanning...**.
- **Sort** (Networks view): by **signal** (strongest first) or by **channel**.
- **SDR spectrum** (band charts): the radio sweeps the whole band and draws behind the networks the
  average level as a green area and the highest level seen (max hold) as a light green line above it:
  short bursts show in the line, steady signals in the area. That also shows Bluetooth, video senders, wireless cameras and
  microwave ovens (2.4 GHz). The 2.4 GHz band needs a radio up to 2.5 GHz, 5 and 6 GHz one up to 6 GHz
  (ADALM-Pluto, HackRF; not an RTL-SDR); the level is as calibrated as the spectrum analyser
  (its **Level offset**). While the sweep runs, the transceiver does not receive. A radio that
  does not reach the band shows **This radio does not reach this band**.
- The view, auto scan and sort are remembered; the SDR spectrum starts off every time.
- **Clear hold** (only with SDR spectrum on): starts the max hold of the sweep again.

## Notes

- On the Pi a new scan runs through the root helper (`pluto-netcfg wifi-scan rescan`): NetworkManager
  only lets root ask for one, and otherwise keeps showing its old list (often only the network the Pi
  is connected to).
- The signal of the adapter is an estimate: on Linux (the Pi) it comes as a percentage and is converted
  to dBm (`percentage / 2 - 100`).
- Wi-Fi frames are not decoded (20-160 MHz wide channels against the radio's 2 MHz): the scanner only
  shows what the access points announce, and what the radio measures.
- Network names and addresses are shown on the screen only; they never go into the service log.
- Without a Wi-Fi adapter (or when Wi-Fi is switched off in Settings - Network) the list stays empty;
  the SDR spectrum still works.

- [Back to the instruments](Measuring-instruments)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
