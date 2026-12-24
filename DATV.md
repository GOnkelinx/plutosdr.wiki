Digital amateur television: receive and transmit DVB-S2 and DVB-S. The screen comes in two
separate modes, chosen with **MODE**; they look the same but keep their own settings:

- **QO-100 DATV**: the wideband transponder of QO-100 (uplink 2401.5-2410.0 MHz, downlink
  10491-10499.5 MHz) through the QO-100 converters, with BATC's wideband spectrum and chat, the
  mosaic, the channel picker, the dish finder and "Receive own signal". Transmitting only within
  the QO-100 DATV limits (2403.25-2409.75 MHz). Everything on this page is about this mode unless
  it says otherwise.
- **DATV**: DATV on any other band (e.g. 1255 MHz or 437 MHz) through the radio's own converter
  profile, never the QO-100 one. No BATC spectrum, no chat, no mosaic, no channel picker, no dish
  finder: the spectrum under the picture is the receiver's own (2 MHz around the receive
  frequency, **tap** in it to tune there, in steps of 5 kHz), the channel keys go to the next
  signal in it (else 100 kHz further), and receive and transmit frequency are set apart (both
  start at 1255 MHz). Transmitting only within the list of transmit bands (your licence).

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

## The screen

Open it from **MODE**; the screen that was open comes back at the next start. Opening
**QO-100 DATV** switches the QO-100 converter profile on; opening **DATV** switches back to the
profile used before QO-100. Opening stops a running crystal measurement on a DAB transmitter
("Measurement stopped."). **Back** (the last key at the
bottom) goes back to the transceiver; it is grey while you transmit ("Transmitting: press STOP
before going back").

The bar at the top, from left to right:

- The **tile at the top left** is the same as on the radio screen: the speaker (received sound)
  with its volume and level meter, under it the microphone (the sound you transmit with the
  picture) with its level. **Tap** it for the [Volume](Transceiver#volume) window (sound card and
  microphone, speaker volume, microphone level); a **double tap** on a line mutes the speaker or
  the microphone, or gives it back.
- **Receive** / **Transmit** switch the view (remembered).
- A status line: where you are tuned, e.g. "QO-100 10497.750 MHz · N10" in the receive view,
  "Uplink 2409.250 MHz · N10" in the transmit view (DATV: "Receive ..." / "Transmit ..."); in the
  mosaic which station is being looked at. Messages appear there in orange for a few seconds.
- The **clock** (tap it for the [world clock](World-clock)) and under it the processor load of the
  computer (all cores together, once a second).
- **?** opens this page.

All frequencies are sky frequencies: the transverter / LNB profile (QO-100) converts them for the
SDR. A program built without FFmpeg says "Built without FFmpeg: no picture, no sound and no
transmitter" and only shows the signal information.

The settings of this screen (frequencies, rates, standard, source, test picture, texts, channel
memories, open panels, view, panel widths, picture height, mosaic) are kept in the settings
database, separately for the two modes, and come back the next time. **Record TS** is the only
exception: it is always off after a restart.

## Keys at the bottom

As on the transceiver screen, a row of keys at the bottom:

- **CHANNEL** **&lt; Ch** / **Ch >** (first two keys): in the receive view the previous / next
  channel (see [Receive](DATV#receive)); in the transmit view (QO-100 DATV only) the previous /
  next transmit memory channel, grey when there are none.
- **VIEW** (receive view, QO-100 DATV only): **Picture** or **Mosaic**; a tap switches (see
  [Mosaic](DATV#mosaic)).
- **SOURCE** (transmit view): **Test card**, **Camera** or **Video file**; a tap switches
  between the test pictures and the camera.
- **TRANSMIT** / **TX** (transmit view, the place of PTT on the transceiver screen): starts the
  transmission (see [Transmitting](DATV#transmitting)).
- **Back** (last key): back to the transceiver.

The **SOURCE** key takes the camera of the settings when it is there, else the first camera
found ("No camera found" without one); from a camera or a video file it goes back to the test
pictures. The list under **Source** in the side panel keeps every choice.

While on air the transmit key reads **ON AIR mm:ss** / **STOP** in both views; a tap stops the
transmission. **CHANNEL IN USE** on the key (QO-100) means the busy channel guard refuses this
channel; see [Transmitting](DATV#transmitting).

The tuning knob: in the receive view it moves 10 kHz (and leaves the mosaic), in the transmit
view it moves the uplink 10 kHz, in the whole screen it goes to the next channel, in the channel
picker to the next box.

## Side panel

On the right the **side panel** with its lips, as on the transceiver screen: **Settings** (both
views) and, in QO-100 DATV, **Chat**. Tap a lip to open that page, tap the open lip (or the **>**
key under the lips) to close the panel. **Drag** the lips sideways to make the panel wider or
narrower (a quarter to three quarters of the screen). Open/closed, the page and the width are
remembered, separately for the receive and the transmit view. With the panel closed the
transmit picture gets almost the whole screen.

The page **Settings** holds folding panels: tap a title to open or close it (remembered). The
receive view has **Channel** and **Output**, the transmit view **Source**, **Channel +
modulation**, **Power** and, with an ADALM-Pluto, **Pluto modulator**. None of the keys at the
bottom is in the panel.

## Receive

The received picture is shown large (16:9). At its bottom left **tap = full screen** and after it
the signal information:

- without lock: **No signal**, **Searching... 333 kS** (while the symbol rate is scanned) or
  **Signal, no lock (333 kS) · MER ...**; the picture box itself says **No signal** or **No lock**;
- with lock: the service (usually the callsign of the station) and provider, **LOCK** with the
  symbol rate and the MER;
- with a signal: the mode (e.g. DVB-S2 QPSK 2/3), the frequency **Offset**, the useful **TS** rate
  and the packet **errors**;
- the video / sound format, **Recording:** with the file name while recording, and **CPU too slow:
  ... blocks lost** when the computer could not keep up in the last 5 seconds.

**Tap the picture** for the [whole screen](DATV#whole-screen).

Under the picture the **spectrum** shows the whole wideband transponder (10490.5 - 10499.5 MHz),
in the look of BATC's wideband monitor: green bars, dashed lines every MHz and at 5 / 10 / 15 dB
above the noise, the dividers between the beacon, the wide (1 MS) and the narrow part, the
channels of the band plan as blue dashes at the bottom, and above every signal found its symbol
rate and frequency (e.g. 333KS, '497.750; the beacon as **Beacon**; a signal of 1 MS or more
that comes within 0.75 dB of the beacon gets [over-power], as on BATC's monitor). The received
channel is the red line; where you transmit (the downlink of your uplink, as wide as your
signal) is a dark red band with a red bar and **TX**.
With an internet connection the data come from **BATC's monitor** (about 4 times a second);
without one the receiver makes its **own sweep** of the 9 MHz (about every 2 s, only while it
receives nothing and you do not transmit: it pauses while a signal is received, the last sweep
then stays). Until the first data arrive it says "Waiting for the spectrum...".

- **Tap a signal** to tune to it with its symbol rate, on the frequency of its label: the band
  plan's channel when the signal sits close to one, else the 12.5 kHz (25 kHz from 700 kS/s) grid
  of the labels. The beacon and signals above 1000 kS/s
  cannot be received ("This signal cannot be received here"). Elsewhere you tune to the nearest
  channel centre.
- **&lt; Ch** / **Ch >** step through the receive memory channels of
  [Choose channel](DATV-channels) when there are any, whether anyone is on them or not; else
  to the next station in the wideband spectrum, with its frequency and symbol rate as on its label
  (after the last station the first again). The spectrum is BATC's monitor, or without internet the
  program's own sweep through the SDR. With no station in it, the keys go to every narrow channel
  N1 - N14 in turn (after N14 comes N1).
- The **grip** on the border between picture and spectrum: drag it up for a taller spectrum (the
  picture becomes smaller), down for a larger picture; double tap = the normal height.
  Remembered; the mosaic uses the same border.

### Receive settings

Side panel, page **Settings**, panel **Channel**:

- **Frequency (downlink)** (DATV: **Frequency**): tap it to type a frequency (window **Receive
  frequency (sky)**). In QO-100 DATV the channel of the band plan is shown under it, or "not a
  channel of the band plan".
- **Symbol rate**: **Scan** (the receiver measures the bandwidth of the signal and tries the
  usual rates) or 1000, 500, 333, 250, 125, 66 or 33 kS.
- **Standard**: **Automatic** tries DVB-S2 and DVB-S at the same time; choose **DVB-S2** or
  **DVB-S** to save CPU.
- **Choose channel...** (QO-100 DATV only) opens the [channel picker](DATV-channels).
- **Dish finder...** (QO-100 DATV only, under Choose channel...) opens the [QO-100 dish finder](QO-100-dish-finder):
  azimuth, elevation and LNB skew for your position and a beacon meter with a tone for pointing
  the dish. Not while you transmit.

Panel **Output**:

- **Record TS** writes the transport stream to a file datv-&lt;date>-&lt;time>.ts in the settings
  folder (play it with VLC). Always off after a restart. The whole screen shows **REC** meanwhile.
- **UDP output** sends the transport stream to **UDP address:port** (default 127.0.0.1:1234; tap
  the field to type it) for VLC or ffplay ("udp://@:1234").
- **Hardware decoder** (on by default): on the Raspberry Pi H.264 is decoded by the GPU
  (h264_v4l2m2m); H.265 always in software. Off: everything in software.

### Modes and limits

The 1.5 MS/s QO-100 beacon is too wide for the receiver (2.048 MS/s sample rate): the highest
symbol rate is 1000 kS/s, the lowest 33 kS/s. DVB-S2 16APSK (FEC 2/3 to 9/10) and 32APSK (FEC 3/4
to 9/10) are received and sent too; they need a much stronger signal than QPSK (roughly 10 dB
more Es/N0 than QPSK 3/4 for 32APSK). The DVB-S2X modes (8APSK-L and others) are not supported.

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

## Mosaic

QO-100 DATV only. The key **VIEW** shows **Picture** or **Mosaic**; every tap switches between the
picture and a **mosaic**: a tile for every station on the air in the spectrum (at most 9; not
the beacon or signals above 1000 kS/s), in frequency order. Until the spectrum has arrived it says
"No stations on the air yet (waiting for the spectrum)".

There is one receiver, so it tunes to each channel in turn, waits for a lock (7 s, 10 s below
250 kS) and keeps one picture as the tile, with the service name (usually the callsign) in the
corner. Under a tile: channel, symbol rate and how old the picture is ("12 s ago"), or "waiting",
"tuning...", "no lock" or "no picture". The channel being looked at has a blue border and the red
line in the spectrum; the status line says "Mosaic: looking at ... (2 of 5)". A round of six
channels takes about half a minute; with only one station its picture is renewed every 2 s. A
station that has been gone for 30 s loses its tile.

**Tap a tile** to tune to that station and show its picture; tapping the spectrum, the channel
keys or the knob also go back to the picture. The sound is off in the mosaic, and your own receive
frequency is not changed by it (**Picture** returns to it). The mosaic pauses in the transmit
view and comes back with **Receive**. Remembered.

### On the screen: Receive, VIEW Mosaic

![On the screen: Receive, VIEW Mosaic](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_datv_mosaic.png)

| No. | What | What it does |
|---|---|---|
| **1** | Tiles | A tile for every station in the wideband spectrum; one receiver visits them in turn. Tap a tile to receive it. |
| **2** | VIEW | Picture or Mosaic. |
| **3** | State | Which station is looked at now. |

## Whole screen

Tap the received picture: it fills the screen. A bar at the top shows the service, frequency,
channel, symbol rate, mode, MER (REC while recording) and the clock; it hides after 5 seconds, a
tap shows it again. In the bar:

- **Fill** / **Whole picture**: fill the screen and cut a little off the sides of a 16:9
  picture, or show it whole with black bars (remembered);
- **Panels**: back to the normal screen.

The tuning knob steps to the next channel, as **Ch >** does. While you transmit, your own picture
is shown small at the bottom right with a red frame (**ON AIR**); tap it to swap the two pictures.

## Chat

QO-100 DATV only. The lip **Chat** (both views) shows the live chat of BATC's QO-100 wideband
monitor, as on their web page (internet needed): the last 100 messages, the newest at the bottom
(the list follows the newest unless you scrolled back), the time in UTC and the name in yellow.
The head line says "BATC chat: connecting..." or how many people are registered and your name.
A count on the lip shows new messages while the page is not open.

Reading needs no name. To write, register first: type **/nick** followed by your callsign and
name (e.g. "/nick ON9TST Jan", at most 20 characters) in the line at the top and press Enter or
**>**; the name is remembered (both modes, also after a restart). After that every line you send
goes to everybody in the chat. "/nick" alone removes the name again (read only). Text without a
name stays in the line with "Register first: ..."; without a connection: "Not connected to the
BATC chat".

## Transmit

On the left the picture that goes out, large. Under it (only with the side panel open):

- QO-100 DATV: **Back from QO-100**: your own signal as the receiver gets it from the satellite
  (small picture, "Own signal: locked, MER ..." or "Own signal: not received" with the downlink),
  so you see at once whether it arrives. While the Pluto modulates: "Own signal: not while the
  Pluto modulates".
- DATV: **Receiver**: what the receiver gets on its own frequency ("Locked, MER ..." or "No
  signal", with the receive frequency).
- The transport stream and video bit rates: before transmitting the rates that will be used
  ("TS ... kbit/s video ... kbit/s (auto)"), on air the measured ones, the **encoder** in use,
  and **gaps** / **dropped** when pictures could not be made in time. Also why you cannot
  transmit: "This combination does not exist", "This device cannot transmit", "Transmitting is
  switched off (settings)", and "The Pluto modulates (TS over UDP)".

In the side panel (lip **Settings**) the panels below; **TRANSMIT** is in the row of keys at the
bottom.

### Source

- The list: **Test pictures**, a **Video file** or a camera. Cameras are listed automatically: the
  Raspberry Pi camera (ribbon cable, through rpicam-vid) and USB cameras (V4L2, MJPEG or YUYV).
  The refresh key next to the list searches again after plugging one in. A camera of the
  settings that is not plugged in stays in the list as **Camera (not found)**. When the camera
  disappears while transmitting, the test card is sent with NO CAMERA until it is back.
- The key under the list: with **Test pictures** it shows the chosen picture and opens the
  [test pictures](DATV-test-pictures) (built-in cards and your own pictures, with callsign,
  clock and text over them); with a camera it reads **Texts on the camera: on** / **off** and
  opens the editor of the texts over the camera picture.
- **Video file**: type the path of the file (any format FFmpeg reads; it loops).
- **Rotate camera picture** (only with a camera): **Not rotated**, **90° clockwise**, 180° or
  **90° anticlockwise**; turned a quarter the picture still fills the whole frame (a strip at the
  top and bottom of the camera's view is left out; a Pi camera is then asked for an upright
  picture, so nothing is enlarged). While the camera starts (about half a second) black is sent,
  and a late picture repeats the previous one instead of the test card.
- **Zoom** (only with a camera): **Whole picture** and 0.75× zoom out (more of the camera's view,
  black around it), 1× fills the frame, 1.5×, 2×, 3× and 4× zoom in. A Pi camera takes that part
  of its sensor, so the picture stays sharp; it restarts for it (about half a second, the last
  picture stays meanwhile). A USB camera's picture is cut and enlarged by this program.
- **Move the picture** (only with a camera): the arrows move the view a quarter of the room there
  is, in the direction of the picture as you see it (also when it is rotated); the house button
  puts it back in the middle. The text below says where it is ("Middle", "25 % right, 50 % up");
  arrows without room are grey and the text then says "zoom in to move the picture" (or only
  left / right, up / down). The camera follows 0.6 s after the last press. There is only room in a
  direction when the camera sees more there than is shown: at 1× with a camera turned a quarter
  only up / down moves; zoom in for left / right.

### Channel + modulation

- **Frequency (uplink)** (DATV: **Frequency**): tap it to type it (window **Transmit frequency
  (sky)**). QO-100: downlink minus 8089.5 MHz; the default is 2409.25 MHz.
- **Choose channel...** (QO-100 DATV only): the channel picker with the **transmit memory
  channels**; a tap on one sets the uplink and symbol rate of that channel.
- **Modulation**: DVB-S2 QPSK, DVB-S2 8PSK, DVB-S QPSK, DVB-S2 16APSK or DVB-S2 32APSK.
- **Symbol rate**: 1000, 500, 333, 250, 125, 66 or 33 kS. Picture size and frame rate stay as you
  set them. When the video bit rate is very low for them, the status under the picture says
  "Low bit rate for ...": a smaller picture or frame rate then looks better (for instance 320x240 at
  15 fps up to 125 kS, 640x480 at 25 fps up to 500 kS).
- **FEC**: the code rates of the chosen modulation: DVB-S2 QPSK 1/4 to 9/10, 8PSK 3/5 to 9/10,
  16APSK 2/3 to 9/10, 32APSK 3/4 to 9/10, DVB-S 1/2 to 7/8. A rate that does not exist in the new
  modulation becomes the nearest lower one.
- **Frame**: **Normal** or **Short** (DVB-S2).
- **Roll-off**: 0.35, 0.25 or 0.20 (DVB-S2; DVB-S always uses 0.35).
- **Pilots** (DVB-S2): pilot symbols help the receiver at low signal levels and with drift.
- **Picture size**: 320x240, 640x360, 640x480, 720x576, 960x540 or 1280x720 (at first 960x540).
- **Frame rate**: 10, 15, 20, 25 or 30 fps (at first 15). Picture size and frame rate are
  remembered and stay as they are when you change the symbol rate.
- **Video codec**: H.264 or H.265. H.265 is made by the processor: a Raspberry Pi 4 uses its
  fastest setting. H.264 is made by the video chip of the Raspberry Pi 4. The video bit rate
  follows from the symbol rate, modulation and FEC (shown under the picture).
- **Sound (microphone)**: the microphone goes along.
- **Sound codec**: **AAC** (AAC-LC; 24 kbit/s up to 66 kS, 32 kbit/s up to 250 kS, 48 kbit/s above it,
  so more is left for the picture) or **MP2** (MPEG audio layer II, 64 kbit/s, for a receiver that
  cannot play AAC).

### Power

- The slider **Power 0-100 %**: the transmit level (remembered for this screen and kind of radio).
  Raise it slowly while you watch your own signal.
- **Receive own signal** (QO-100 DATV only, on by default): the receiver follows the uplink
  (downlink = uplink + 8089.5 MHz, same symbol rate). Choosing another channel to receive in the
  channel picker switches it off.

### Transmitting

**TRANSMIT** / **TX** starts the transmission; it is grey when this radio cannot transmit or
transmitting is off in the settings. On air the key shows **ON AIR** with the time on air and
**STOP**. Before it starts the program checks:

- the combination of modulation and FEC exists ("This combination does not exist");
- the whole signal (symbol rate x (1 + roll-off)) lies within your transmit bands ("Outside the
  transmit bands"; the key then has a red mark). QO-100 DATV: also the centre within the QO-100
  DATV limits (2403.250-2409.750 MHz, a row of the transmit band list; see
  [Transverter](Settings-Transverter#qo-100));
- **Busy channel guard** (QO-100): when BATC's wideband monitor shows a station on your channel,
  the key reads **CHANNEL IN USE** and TX is refused; a tap says which signal ("Channel in use
  (10497.750 MHz 333 kS on BATC's monitor): not transmitted"). Both bandwidths count: yours
  (symbol rate x (1 + roll-off)) and the other's (taken with roll-off 0.35), so a neighbour that
  is too close also blocks. Without BATC's monitor (no internet, or no data for 10 s) the guard
  does not apply. Your own signal, just switched off, does not count for 20 s;
- with **Let the Pluto modulate**: the Pluto answers over MQTT (else: switch it off to transmit
  with this program).

A transmit memory channel chosen while on air (channel keys or channel picker) stops the
transmitter and starts it again on the new channel.

Transmitting follows the same safety rules as the transceiver: transmit must be allowed in the
settings and nothing is sent until you press TX. DATV has its own **Transmit timeout DATV**
([Settings > Transmit](Settings-Transmit#transmitting)): **Never** by default, or 5 minutes up to 24 hours;
it is read when the DATV screen opens. The BATC band plan asks that a signal stays at least 1 dB
below the beacon. How to connect the dish, the LNB and the amplifier:
[test setup](DATV-test-setup).

### Pluto modulator

Only with an ADALM-Pluto, in the transmit view.

- **Pluto modulator**: what the Pluto's own firmware reports, one row per value. The dot before
  the title: green = connected, orange = connecting ("Connecting to the Pluto (192.168.2.1)..."),
  grey = no answer. F5OEO's PlutoDVB2 firmware can make the DVB-S2 signal inside the Pluto and
  sends its status over MQTT every second: **Firmware** version, **Modulator** (**off · this
  program** = this program makes the signal itself, the normal case), **Transmitter** (**ON** or
  **off (muted)**, with its gain), **Frequency**, its **DVB-S2** settings, **Frame** (with or
  without pilots), the **TS input** and the temperature of the **AD936x**. The last line says how
  old the last report is ("· read only" while **Let the Pluto modulate** is off). **No answer**
  means the Pluto has Analog Devices' firmware (no MQTT): nothing is missing then.
- **Let the Pluto modulate** (only with F5OEO's firmware, off by default): at TX the Pluto makes
  the DVB-S2 signal itself; this program only makes the picture and sound (the transport stream)
  and sends it over UDP to the TS address the Pluto reports. Frequency, symbol rate,
  constellation, FEC, frame, pilots and power are sent to the Pluto over MQTT: first muted, then
  the settings, then the transmitter on. STOP mutes it and puts its modulator back to **pass**.
  Safety: if this program stops, hangs or loses the network while transmitting, the Pluto mutes
  its transmitter by itself within a few seconds (MQTT "last will"). Only DVB-S2; the Pluto uses
  its own roll-off; not with an up-converter that inverts the spectrum. It cannot be changed
  while transmitting ("Stop transmitting first.") or while the Pluto restarts. While the Pluto
  modulates, its firmware runs the AD936x at 32 x the symbol rate (also the receiver), so this
  Pluto cannot receive your own signal then; after STOP this program puts its 2.048 MS/s back.
- **Restart the Pluto when the modulator changes** (on by default; kept apart for DATV and QO-100
  DATV): switching **Let the Pluto modulate** on or off then restarts the Pluto ("Modulator
  changed: the Pluto restarts (about 40 s)."; the radio drops off USB and is found again by
  itself), because the firmware otherwise keeps the transmitter and sample rate of the other
  modulator. Off: restart it yourself when transmitting fails after a switch. On a computer
  without ssh the program says "Restart the Pluto yourself (power off and on) before
  transmitting."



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
