Digital amateur television: receive and transmit DVB-S2 and DVB-S, made for the wideband
transponder of QO-100 (uplink 2401.5-2410.0 MHz, downlink 10491-10499.5 MHz). Open it from
**MENU > DATV**; **&lt; Transceiver** goes back, **Receive** / **Transmit** switch the view, the **?**
at the top right opens this page. All frequencies are sky frequencies: the transverter / LNB
profile (QO-100) converts them for the SDR. The bar at the top shows where you are tuned and the
channel of the band plan (e.g. N10); messages appear there in orange for a few seconds.

The settings of this screen (frequencies, rates, test picture, favourite channels, open panels)
are kept in the settings database and come back the next time.

## Receive

The received picture is shown large (16:9). A line at its bottom gives the service (the callsign
of the station), the symbol rate, the mode and the MER. **Tap the picture** for the whole screen
(see below).

Under the picture the **spectrum strip** shows the 2 MHz the receiver sees, with the channel grid
of the band plan (thin lines every 250 kHz, brighter every 500 kHz) and the received channel in
red. **Tap a signal** to tune to the channel centre nearest to it. The keys **&lt; Ch** and **Ch >**
step to the next occupied channel (a signal at least 3 dB above the noise), or to the next
channel when none is seen. The tuning knob moves 10 kHz.

On the right three panels; tap a title to open or close it (remembered). The handle with the arrow
on the left edge of the panels (both views): **tap** it to fold the panels in, leaving only the
**TX** key (transmit view: the picture then gets almost the whole screen) or the channel keys and
the spectrum strip (receive view); tap it again to open them. **Drag** it to the left to pull the panels wider over the picture (long texts then fit; the
picture becomes smaller meanwhile), to the right to make them narrow again. The width is remembered.

- **Signal**: **LOCK** with the symbol rate, else "Signal, no lock" or "Searching...". Below it
  the **MER** (signal quality in dB), the carrier offset, the transport stream rate and the
  number of damaged packets, the received mode (e.g. DVB-S2 QPSK 2/3), service and provider,
  video and sound format.
- **Channel**: **Frequency (downlink)**: tap it to type a frequency; the channel of the band plan
  is shown under it. **Symbol rate**: 33 to 1000 kS/s, or **Scan** (the receiver measures the
  bandwidth of the signal and tries the usual rates). **Standard**: Automatic tries DVB-S2 and
  DVB-S at the same time; choose one to save CPU. **Band plan + spectrum...** opens the
  [channel picker](DATV-channels).
- **Output**: **Record TS** writes the transport stream to a file datv-&lt;date>-&lt;time>.ts in the
  settings folder (play it with VLC). **UDP output** sends it to address:port (default
  127.0.0.1:1234) for VLC or ffplay ("udp://@:1234"). **Hardware decoder**: on the Raspberry Pi
  H.264 is decoded by the GPU (h264_v4l2m2m); H.265 in software.

The 1.5 MS/s QO-100 beacon is too wide for the receiver (2.048 MS/s sample rate): the highest
symbol rate is 1000 kS/s. 16APSK and 32APSK are not supported.

### On the screen: DATV receive

![On the screen: DATV receive](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv.png)

| No. | What | What it does |
|---|---|---|
| **1** | &lt; Transceiver | Back to the radio. |
| **2** | Receive | This view. |
| **3** | Transmit | Send a test card, a video or a camera. |
| **4** | Channel | The downlink frequency and its QO-100 channel. |
| **5** | Picture | The received picture. Tap = full screen. |
| **6** | Spectrum | The 2 MHz around the channel. Tap a signal to tune to it. |
| **7** | Signal | LOCK, symbol rate and MER. Tap a title to open or close a panel. |
| **8** | Channel | Frequency, symbol rate, standard, band plan + spectrum. |
| **9** | Output | Record TS, UDP output, hardware decoder. |
| **10** | Handle | Tap = fold the panels in or out. Drag to the left = wider panels. |
| **11** | &lt; Ch | The previous occupied channel. |
| **12** | Ch > | The next occupied channel. |

## Whole screen

Tap the received picture: it fills the screen. A bar at the top shows the service, frequency,
channel, symbol rate, mode, MER and the clock; it hides after 5 seconds, a tap shows it again.
In the bar: **Fill** / **Whole picture** (fill the screen and cut a little off the sides of a
16:9 picture, or show it whole with black bars) and **Panels** (back). The tuning knob steps to
the next occupied channel. While you transmit, your own picture is shown small at the bottom
right with a red frame (ON AIR); tap it to swap the two pictures.

## Transmit

On the left the picture that goes out, large. Under it **Back from QO-100**: your own signal as
the receiver gets it from the satellite (small picture, lock and MER), so you see at once
whether it arrives. Under that the transport stream and video bit rates.

On the right the panels **Source**, **Channel + modulation** and **Power**, and the **TX** key:

- **Source**: **Test pictures** (the key under it opens the [test pictures](DATV-test-pictures):
  built-in cards and your own pictures, with callsign, clock and text over them), a **Video
  file** (any format FFmpeg reads; it loops) or a camera. Cameras are listed automatically: the
  Raspberry Pi camera (ribbon cable, through rpicam-vid) and USB cameras (V4L2, MJPEG or YUYV).
  The refresh key searches again after plugging one in. When the camera disappears the test card
  is sent with NO CAMERA until it is back. **Rotate camera picture** (only with a camera): not
  rotated, 90° clockwise, 180° or 90° anticlockwise; turned a quarter the picture still fills the
  whole frame (a strip at the top and bottom of the camera's view is left out; a Pi camera is then
  asked for an upright picture, so nothing is enlarged). While the camera starts (about half a
  second) black is sent, and a late picture repeats the previous one instead of the test card.
  **Zoom** (only with a camera): **Whole picture** and 0.75× zoom out (more of the camera's view,
  black around it), 1× fills the frame, 1.5× to 4× zoom in. A Pi camera takes that part of its
  sensor, so the picture stays sharp; it restarts for it (about half a second, the last picture
  stays meanwhile). A USB camera's picture is cut and enlarged by this program.
  **Move the picture**: the arrows move the view a quarter of the room there is, in the direction
  of the picture as you see it (also when it is rotated); the house button puts it back in the
  middle. The text below says where it is; arrows without room are grey. The camera follows 0.6 s after the last press. There is
  only room in a direction when the camera sees more there than is shown: at 1× with a camera
  turned a quarter only up / down moves; zoom in for left / right.
- **Channel + modulation**: **Frequency (uplink)** (downlink minus 8089.5 MHz; with the QO-100
  profile the centre must lie between 2403.250 and 2409.750 MHz), **Band plan + spectrum...**
  ("Transmit here" in the channel picker sets the uplink of a channel), **Symbol rate**,
  **Modulation** (DVB-S2 QPSK / 8PSK, DVB-S QPSK), **FEC**, **Frame** (normal or short),
  **Roll-off**, **Pilots**, **Picture size** and **Frame rate** (changing the symbol rate
  proposes a size: 320x240 at 15 fps up to 125 kS/s, 640x480 at 25 fps up to 500 kS/s, 1280x720
  for 1000 kS/s), **Video codec** H.264 or H.265 and **Sound (microphone)** (MPEG audio layer II,
  64 kbit/s). H.265 is made by the processor: a Raspberry Pi 4 uses its fastest setting. H.264 is
  made by the video chip of the Raspberry Pi 4.
- **Power**: the transmit level (remembered for this screen and kind of radio). **Receive own
  signal**: the receiver follows the uplink (downlink = uplink + 8089.5 MHz, same symbol rate);
  choosing another channel to receive switches it off.
- **TX** starts the transmission; while on air the key shows **STOP** and the time on air.
- **Pluto modulator** (only with an ADALM-Pluto): what the Pluto's own firmware reports, one row
  per value. The dot before the title: green = connected, orange = connecting, grey = no answer.
  F5OEO's PlutoDVB2 firmware can make the DVB-S2 signal inside the Pluto and sends its status over
  MQTT every second: firmware version, whether its modulator is in use (**off** = this program makes
  the signal itself, the normal case), whether its transmitter is on or muted, its frequency and
  gain, its DVB-S2 settings, the TS input and the temperature of the AD936x. **No answer**
  means the Pluto has Analog Devices' firmware (no MQTT): nothing is missing then. With
  **Let the Pluto modulate** off (the default) the panel only reads.
- **Let the Pluto modulate** (only with F5OEO's firmware): at TX the Pluto makes the DVB-S2 signal
  itself; this program only makes the picture and sound (the transport stream) and sends it over
  UDP to the TS address the Pluto reports. Frequency, symbol rate, constellation, FEC, frame,
  pilots and power are sent to the Pluto over MQTT: first muted, then the settings, then the
  transmitter on. STOP mutes it and puts its modulator back to **pass**. Safety: if this program
  stops, hangs or loses the network while transmitting, the Pluto mutes its transmitter by itself
  within a few seconds (MQTT "last will"). Only DVB-S2; the Pluto uses its own roll-off; not with
  an up-converter that inverts the spectrum. It cannot be changed while transmitting. While the
  Pluto modulates, its firmware runs the AD936x at 32 x the symbol rate (also the receiver), so
  this Pluto cannot receive your own signal then; after STOP this program puts its 2.048 MS/s back.

Transmitting follows the same safety rules as the transceiver: transmit must be enabled in the
settings, nothing is sent until you press TX, and the transmit timeout stops it. Raise the power
slowly while you watch your own signal: the BATC band plan asks that a signal stays at least
1 dB below the beacon. How to connect the dish, the LNB and the amplifier: [test setup](DATV-test-setup).



### On the screen: DATV transmit

![On the screen: DATV transmit](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv_tx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Picture | What goes out. Tap = full screen. |
| **2** | Back from QO-100 | Your own signal as the satellite sends it back. |
| **3** | State | Downlink, bit rates, and why transmitting is not possible. |
| **4** | Source | Test pictures, a video file or a camera; rotate, zoom, move. |
| **5** | Channel + modulation | Uplink frequency, mode, symbol rate, FEC. Power and the Pluto below. |
| **6** | Handle | Tap = fold the panels in (larger picture). Drag to the left = wider panels. |
| **7** | TX | Start or stop transmitting. Transmitting must be switched on in the settings. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
