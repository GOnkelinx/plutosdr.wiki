Digital amateur television: receive and transmit DVB-S2 and DVB-S. The screen comes in two
separate modes, chosen with **MODE**; they look the same but keep their own settings:

- **QO-100 DATV**: the wideband transponder of QO-100 (uplink 2401.5-2410.0 MHz, downlink
  10491-10499.5 MHz) through the QO-100 converters, with BATC's wideband spectrum and chat, the
  mosaic, the channel keys and "Receive own signal". Transmitting only within 2403.25-2409.75 MHz.
  Everything on this page is about this mode unless it says otherwise.
- **DATV**: DATV on any other band (e.g. 1255 MHz or 437 MHz) through the radio's own converter
  profile, never the QO-100 one. No BATC spectrum, no chat, no mosaic, no QO-100 channels: the
  spectrum under the picture is the receiver's own (2 MHz around the receive frequency, **tap** in
  it to tune there), the channel keys go to the next signal in it (else 100 kHz further), and
  receive and transmit frequency are set apart. Transmitting only within the list of transmit
  bands (your licence).

Open it from **MODE** (or the last one comes back at the next start); **Back** (the last key at the bottom) goes back, **Receive** / **Transmit** switch the view, the **?**
at the top right opens this page. All frequencies are sky frequencies: the transverter / LNB
profile (QO-100) converts them for the SDR. The bar at the top shows where you are tuned and the
channel of the band plan (e.g. N10); messages appear there in orange for a few seconds. Under the clock the
processor load of the computer (all cores together, once a second) is shown.

The **tile at the top left** is the same as on the radio screen: the speaker (received sound) with
its volume and level meter, under it the microphone (the sound you transmit with the picture) with
its level. **Tap** it for the **Volume** window (sound card and microphone, speaker volume,
microphone level); a **double tap** on a line mutes the speaker or the microphone, or gives it back.

The settings of this screen (frequencies, rates, test picture, favourite channels, open panels)
are kept in the settings database and come back the next time.

## On the screen: MODE DATV (other bands than QO-100)

![On the screen: MODE DATV (other bands than QO-100)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datvt.png)

| No. | What | What it does |
|---|---|---|
| **1** | Frequency | Where the view is tuned. No QO-100 channel names in this mode. |
| **2** | Picture | Here the demo source sends its own test card back to itself, so there is a picture. Tap = full screen. |
| **3** | Spectrum | The receiver's own spectrum, 2 MHz around the receive frequency. Tap = tune there. Red = where you transmit. |
| **4** | &lt; Ch  Ch > | The previous / next signal in the spectrum, else 100 kHz lower / higher. |
| **5** | STOP | On air: stops transmitting (in both views). Transmitting stays within your list of transmit bands. |
| **6** | Back | Grey while on air: stop first. |
| **7** | Settings | The settings of this mode, kept apart from QO-100 DATV. No Chat lip and no mosaic here. |

## Receive

The received picture is shown large (16:9). At its bottom left **tap = full screen** and after it the signal information: without
lock **No signal**, **Searching...** or **Signal, no lock** (with the MER); with lock the service
(the callsign of the station), **LOCK**, the symbol rate, the mode and the MER, then the frequency
offset, the useful TS rate and the packet errors, video / sound format, a recording in progress and
a warning when the CPU is too slow. **Tap the picture** for the whole screen
(see below).

Under the picture the **spectrum** shows the whole wideband transponder (10490.5 - 10499.5 MHz),
in the look of BATC's wideband monitor: green bars, dashed lines every MHz and at 5 / 10 / 15 dB
above the noise, the dividers between the beacon, the wide (1 MS) and the narrow part, the
channels of the band plan as blue dashes at the bottom, and above every signal found its symbol
rate and frequency (e.g. 333KS, '497.750). The received channel is the red line; where you transmit
(the downlink of your uplink, as wide as your signal) is a dark red band with a red bar and **TX**. With an internet
connection the data come from **BATC's monitor** (about 4 times a second); without one the
receiver makes its **own sweep** of the 9 MHz (about every 2 s, only while it receives nothing:
it pauses while a signal is received, the last sweep then stays). **Tap a signal** to tune to it with its symbol rate (the beacon and
signals above 1000 kS/s cannot be received); elsewhere you tune to the nearest channel centre.
The keys **&lt; Ch** and **Ch >** at the bottom step through the receive memory channels of
[Choose channel](DATV-channels) when there are any; else to the next occupied channel (a
signal at least 3 dB above the noise), or to the next channel when none is seen. In the transmit
view **&lt; Ch** / **Ch >** step through the transmit memory channels only (also on air: stop and
start again there); without any they are grey. The tuning knob moves 10 kHz. The **grip**
on the border between picture and spectrum: drag it up for a taller spectrum (the picture becomes
smaller), down for a larger picture; double tap = the normal height. Remembered;
the mosaic uses the same border.

The key **VIEW** next to them shows **Picture** or **Mosaic**; every tap switches between the picture and a **mosaic**: a tile for every
station on the air in the spectrum (at most 9; not the beacon or signals above 1000 kS/s). There is
one receiver, so it tunes to each channel in turn, waits for a lock (7 s, 10 s below 250 kS) and
keeps one picture as the tile, with the service name (usually the callsign) in the corner. Under a
tile: channel, symbol rate and how old the picture is, or "tuning...", "no lock" or "no picture".
The channel being looked at has a blue border and the red line in the spectrum. A round of six
channels takes about half a minute. **Tap a tile** to tune to that station and show its picture;
tapping the spectrum, the channel keys or the knob also go back to the picture. The sound is off
in the mosaic, and your own receive frequency is not changed by it (Picture returns to it). The
mosaic pauses in the transmit view and comes back with Receive. Remembered.

On the right the **side panel** with the lip **Settings**, as on the transceiver screen: tap the
lip to open or close it, the **>** key under it closes it too; **drag** the lip sideways to make
the panel wider or narrower. Open/closed and the width are remembered, separately for the receive
and the transmit view. With the panel closed the transmit picture gets almost the whole screen.
The keys are in the row at the bottom, as on the transceiver screen: in both views first the two
channel keys (transmit view: the transmit memory channels), then in the receive view VIEW, in the
transmit view **SOURCE** (each tap switches between the test pictures and the camera; the list under
Source keeps every choice, also a video file), then **TRANSMIT** (while on air it shows STOP in both
views) and last **Back** to the transceiver; Back does not work while on air (press STOP first).
None is in the panel. In the panel the folding panels;
tap a title to open or close it (remembered).

The lip **Chat** (both views) shows the live chat of BATC's QO-100 wideband monitor, as on their web
page (internet needed): the last 100 messages, the newest at the bottom, the time in UTC and the name
in yellow; the head line says how many people are registered. A count on the lip shows new messages
while the page is not open. Reading needs no name. To write, register first: type
**/nick** followed by your callsign and name (e.g. "/nick ON9TST Jan", at most 20 characters) in the
line at the top and press Enter or **>**; the name is remembered. After that every line you send goes
to everybody in the chat. "/nick" alone removes the name again (read only).

- **Channel**: **Frequency (downlink)**: tap it to type a frequency; the channel of the band plan
  is shown under it. **Symbol rate**: 33 to 1000 kS/s, or **Scan** (the receiver measures the
  bandwidth of the signal and tries the usual rates). **Standard**: Automatic tries DVB-S2 and
  DVB-S at the same time; choose one to save CPU. **Choose channel...** opens the
  [channel picker](DATV-channels).
- **Output**: **Record TS** writes the transport stream to a file datv-&lt;date>-&lt;time>.ts in the
  settings folder (play it with VLC). **UDP output** sends it to address:port (default
  127.0.0.1:1234) for VLC or ffplay ("udp://@:1234"). **Hardware decoder**: on the Raspberry Pi
  H.264 is decoded by the GPU (h264_v4l2m2m); H.265 in software.

The 1.5 MS/s QO-100 beacon is too wide for the receiver (2.048 MS/s sample rate): the highest
symbol rate is 1000 kS/s. DVB-S2 16APSK (FEC 2/3 to 9/10) and 32APSK (FEC 3/4 to 9/10) are
received and sent too; they need a much stronger signal than QPSK (roughly 10 dB more Es/N0 than
QPSK 3/4 for 32APSK). The DVB-S2X modes (8APSK-L and others) are not supported.

### On the screen: DATV receive

![On the screen: DATV receive](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv.png)

| No. | What | What it does |
|---|---|---|
| **1** | Sound | Speaker and microphone with their level meters. Tap = Volume window; double tap = mute. |
| **2** | Receive | This view. |
| **3** | Transmit | Send a test card, a video or a camera. |
| **4** | Channel | The downlink frequency and its QO-100 channel; messages appear here in orange. |
| **5** | Clock, CPU | The clock (tap = world clock) and the processor load of the computer. |
| **6** | Picture | The received picture. Tap = full screen. The line at its bottom: the signal (lock, symbol rate, mode, MER, errors). |
| **7** | Grip | Drag up or down: a taller spectrum or a larger picture. Double tap = normal. |
| **8** | Spectrum | The whole wideband transponder (BATC's monitor, else an own sweep). Tap a signal to receive it. Red = where you transmit. |
| **9** | &lt; Ch  Ch > | Your receive memory channels; without them the previous / next occupied channel. |
| **10** | VIEW | Picture or mosaic: each tap switches. |
| **11** | Back | Back to the transceiver. Not while on air. |
| **12** | Settings | The settings of this view. Tap = open or close; drag sideways = wider or narrower. |
| **13** | Chat | BATC's QO-100 wideband chat. A number = new messages. |
| **14** | Channel, Output | Frequency, symbol rate, standard, Choose channel (band plan + memory channels); record TS, UDP output. Tap a title to open or close it. |
| **15** | > | Closes the side panel. |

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

In the side panel (lip **Settings**) the panels **Source**, **Channel + modulation** and **Power**; **TRANSMIT** is in the row of keys at the bottom:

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
  profile the centre must lie between 2403.250 and 2409.750 MHz), **Choose channel...**
  (a transmit memory channel of the channel picker sets the uplink of a channel), **Symbol rate**,
  **Modulation** (DVB-S2 QPSK / 8PSK / 16APSK / 32APSK, DVB-S QPSK), **FEC**, **Frame** (normal or short),
  **Roll-off**, **Pilots**, **Picture size** and **Frame rate** (changing the symbol rate
  proposes a size: 320x240 at 15 fps up to 125 kS/s, 640x480 at 25 fps up to 500 kS/s, 1280x720
  for 1000 kS/s), **Video codec** H.264 or H.265 and **Sound (microphone)** (MPEG audio layer II,
  64 kbit/s). H.265 is made by the processor: a Raspberry Pi 4 uses its fastest setting. H.264 is
  made by the video chip of the Raspberry Pi 4.
- **Power**: the transmit level (remembered for this screen and kind of radio). **Receive own
  signal**: the receiver follows the uplink (downlink = uplink + 8089.5 MHz, same symbol rate);
  choosing another channel to receive switches it off.
- **TX** starts the transmission; while on air the key shows **STOP** and the time on air.
- **Busy channel guard** (QO-100): when BATC's wideband monitor shows a station on your channel, the
  key reads **CHANNEL IN USE** and TX is refused; a tap says which signal (frequency, symbol rate).
  Both bandwidths count: yours (symbol rate x (1 + roll-off)) and the other's (taken with roll-off
  0.35), so a neighbour that is too close also blocks. Without BATC's monitor (no internet, or no
  data for 10 s) the guard does not apply. Your own signal, just switched off, does not count for 20 s.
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
- **Restart the Pluto when the modulator changes** (on by default; kept apart for DATV and QO-100
  DATV): switching **Let the Pluto modulate** on or off then restarts the Pluto (about 40 s; the radio
  drops off USB and is found again by itself), because the firmware otherwise keeps the transmitter
  and sample rate of the other modulator. Off: restart it yourself when transmitting fails after a
  switch. On a computer without ssh restart it yourself anyway.

Transmitting follows the same safety rules as the transceiver: transmit must be enabled in the
settings, nothing is sent until you press TX, and the transmit timeout stops it. Raise the power
slowly while you watch your own signal: the BATC band plan asks that a signal stays at least
1 dB below the beacon. How to connect the dish, the LNB and the amplifier: [test setup](DATV-test-setup).



### On the screen: DATV transmit

![On the screen: DATV transmit](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv_tx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Picture | What goes out. Tap = full screen. With the side panel closed it gets almost the whole screen. |
| **2** | Back from QO-100 | Your own signal as the satellite sends it back. |
| **3** | State | Downlink, bit rates, and why transmitting is not possible. |
| **4** | &lt; Ch  Ch > | Your transmit memory channels (grey without them); on air the transmission moves along. |
| **5** | SOURCE | Test pictures or camera: each tap switches. |
| **6** | TRANSMIT | Start transmitting (STOP while on air). CHANNEL IN USE: BATC's monitor shows a station there. |
| **7** | Back | Back to the transceiver. Not while on air. |
| **8** | Source | Test pictures (tap the picture to choose and place the texts), a video file or a camera. |
| **9** | Channel + modulation | Uplink frequency, Choose channel (band plan + transmit memory channels), mode, symbol rate, FEC. Power and the Pluto below. |
| **10** | Settings | The settings of this view; the lip Chat beside it is the BATC chat. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
