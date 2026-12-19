The main screen is the receiver and transmitter: at the top the frequency and the status, in
the middle the spectrum and the waterfall, at the bottom seven soft keys. With a decoder
active the screen switches to the decoder view (see [Decoders](Digital-modes)).

Every popup opened from this screen has a **?** button next to **Close** that opens the
matching part of this page. Tapping the dark area beside a popup also closes it.

## On the screen: The main screen, top half

![On the screen: The main screen, top half](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_main.png)

| No. | What | What it does |
|---|---|---|
| **1** | Volume | Top line speaker, bottom line microphone. Tap = the Volume window. Mouse wheel on a line: that level. Double tap on a line: mute (red) / back. |
| **2** | TX POWER | Opens the slider for the transmit power, 0 to 100 %. |
| **3** | SQL | Squelch: silence when there is no signal. In FM also the CTCSS / DTCS tones. |
| **4** | GAIN | Gain of the receiver. Tap = slider, tap twice = 0 dB. |
| **5** | STEREO / MONO | Only in WFM: choose stereo or mono. Green = stereo is received. |
| **6** | NB | Noise blanker on or off, against pulses. |
| **7** | NR | Noise reduction on or off. |
| **8** | RX | Only shows something: green = a signal opens the squelch, red TX = transmitting. |
| **9** | Frequency | Tap a digit = that digit becomes the tuning step. Hold a digit = type a frequency. |
| **10** | Mode and step | Tap the step = list of tuning steps, mouse wheel over it = the next / previous step. |
| **11** | Memory channel | The channel in use (MEM = none). Tap = the memory channels, mouse wheel = previous / next channel. |
| **12** | Meter | S/Po: signal level on receive, transmit power on transmit; the yellow line is the squelch, drag left or right on the bar to set it. ALC and COMP: how many dB the transmit level control and the speech compressor hold back. |
| **13** | Transmit box | Transmit frequency. Tap = type another one (repeater shift). |
| **14** | Clock | Opens the world clock. |
| **15** | Station and radio | Callsign and the SDR in use. Tap = choose, start, stop or search for a radio. |

## On the screen: The main screen, bottom half

![On the screen: The main screen, bottom half](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_main_2.png)

| No. | What | What it does |
|---|---|---|
| **1** | CENTER / FIX | CENTER: the red line stays in the middle and the picture moves. FIX: the picture stays and the line moves. |
| **2** | HOLD | Freezes spectrum and waterfall. You still hear the radio. |
| **3** | FAST / MID / SLOW | Speed of the waterfall. |
| **4** | REF | Shifts the level: + is brighter and higher, - is darker and lower. |
| **5** | AVERAGE | Off, 2, 4 or 8 pictures averaged: a calmer spectrum. |
| **6** | PEAK HOLD | Keeps the highest level at every frequency visible. |
| **7** | CLEAR PEAK | Starts the peak hold again. |
| **8** | LINE / WHITE / COLOUR | The look of the spectrum. |
| **9** | Spectrum | Tap or drag to tune to a signal. The red line is the receive frequency, the green band what you hear. |
| **10** | Span | Tap = the next, narrower span. After 2 kHz the full width again. |
| **11** | Border | Drag up or down to give spectrum or waterfall more room. Double tap = normal. |
| **12** | Waterfall | The signals of the last time, newest at the top. Tap or drag to tune. |
| **13** | RDS | Only in WFM: name, programme type and text of the station. |
| **14** | Band plan | What these frequencies are used for. Tap = a list to tune to. |
| **15** | MODE | Off, AM, FM, WFM, USB, LSB or CW. |
| **16** | BAND | List of bands, the whole band plan, and typing your own frequency. |
| **17** | MEMORY | The memory channels, in groups. |
| **18** | DECODER | Choose a digital mode: RTTY, SSTV, FT8, APRS, DMR, MeshCore... |
| **19** | SPECTRUM | Choose how much spectrum is shown. In CW this key is CW KEYER, in FM, AM and SSB VOICE (voice memories). |
| **20** | TRANSMIT | Transmitter on and off. Works only when it is allowed in Settings > Transmit. |
| **21** | MENU | Settings, measuring instruments and DATV. |

## Frequency

- The large digits are the receive frequency (the red line in the spectrum). The underlined
  digit is the tuning step.
- **Tap a digit** (1 Hz up to 10 MHz): that digit becomes the tuning step. Tapping a higher
  digit opens the keypad.
- **Long press a digit**: type the frequency on the keypad (see [Keypad](Keypad)).
- The line under the frequency shows the mode and the tuning step. **Tap it** for
  the next step: 1, 10, 100 Hz, 1, 10, 12.5, 25, 50, 100 kHz, 1 MHz, 10 MHz, then 1 Hz again.
- A tuning knob (Icom RC-28) or the tune buttons of a controller move the frequency in
  tuning steps (speed and acceleration: Settings > Controls).
- The **meter** to the right of it has four bars, as on a transceiver:
  - **S/Po**: while receiving the S-meter, S1 to S9 and up to S9+60 dB (red scale above S9). While
    transmitting the output power (0 to 100 %, the lower scale): the power set with TX POWER, times
    what the modulation uses of it. FM and CW show the full value, SSB moves with your voice, AM
    rests at a quarter. It is calculated, not measured at the antenna.
  - **ALC**: in SSB, how much the ALC turns the signal down (0 to 20 dB). Within the red line
    (up to 10 dB) is normal; always far past it: turn the microphone down. Dark when the ALC does
    not work (receiving, AM, FM, CW, ALC off in Settings > Transmit).
  - **COMP**: in SSB with the speech compressor on, how much it compresses (0 to 20 dB).
  - **SWR**: the standing wave ratio. The radios cannot measure it themselves; it stays empty.

## Status chips

The small labels above the frequency:

- **SQL**: the squelch. "SQL off", "SQL" (a threshold is set) or green when a signal opens
  it. Tap it for the squelch slider (see [Squelch](Transceiver#squelch)).
- **T 88.5** (green): the CTCSS tone heard in FM. **TSQ 88.5** (orange): a tone squelch is
  set (tap **SQL** in mode FM) but its tone is not heard.
- **GAIN**: the gain of the receiver itself. Tap it for the slider, **tap twice** for
  0 dB. Red = 0 dB or less (see [Pre-gain](Transceiver#pre-gain)).
- **STEREO** / **MONO**: only in WFM. Tap it to choose. Green = the station is received in
  stereo, grey = no stereo signal, or mono chosen (see [Broadcast FM](Transceiver#broadcast-fm-rds-and-stereo)).
- **REV**: only shown when a repeater shift is set. Tap it to swap receive and transmit
  frequency (listen on the repeater input); blue = reversed.
- **NB** and **NR**: noise blanker and noise reduction. Tap to switch them on (blue) or off
  (grey). With a decoder active they show **NB-** / **NR-**: decoders always get the signal
  without them.
- **2.4K**, **500**: the filter bandwidth in use (not in WFM); see [Filters](Transceiver#filters).
- **DTMF**: only in FM with transmitting allowed: the DTMF keypad and the 1750 Hz tone.
- **RX** / **TX**: RX turns green when the squelch is open, TX (red) while transmitting.

Below the frequency: the mode, the tuning step (tap = list, mouse wheel = next / previous step),
the memory channel and, in FM, AM and SSB with transmitting allowed, the voice memory (see
[Memory channels](Transceiver#memory-channels)). The meter is on the right.

## Volume

The volume tile (top left) has two lines: the **speaker** volume (0-100) and the **microphone**
level (0-100 %), each with a VU meter behind it. A line muted here turns red, the microphone with a
struck-out icon. When the headset's own mute button silences the microphone (many headsets then
deliver exact digital silence), only the icon turns red and struck out.

- **Tap** the tile: the Volume window (below).
- **Mouse wheel** over a line: changes that level (and unmutes it).
- **Double tap** on a line: mutes it; double tap again and it comes back at its last value.

The Volume window:

- **Devices**: the list of sound cards (see [Audio output](Transceiver#audio-output)).
- **Speaker**: the small square key in front of the slider mutes and unmutes (green = on, red =
  muted). The LED meter shows the level that goes to the sound card. The volume is remembered.
- **Microphone**: the same key and slider for the microphone level, the same setting as
  **Microphone gain** in [Settings > Transmit](Settings-Transmit#microphone). The slider runs from 0 to
  100 % with the gain in dB next to it: 1 % = -28 dB, 70 % = 0 dB, 100 % = +12 dB, 0 % = silent.
  The LED meter (green, yellow from -12 dBFS, red from -3 dBFS) shows what the transmitter
  would get; muting the microphone is not remembered after a restart.
- **VOX**: switches the transmitter on by your voice (FM, AM, USB, LSB; transmit must be
  allowed). It is **off after every start**. Next to it: listening / transmitting and the
  threshold. **Threshold** (-60 to 0 dBFS) sets where VOX keys; it is the white line on the
  microphone meter. The hold time is in [Settings > Transmit](Settings-Transmit#voice-fm-am-usb-lsb).

### On the screen: Volume window

![On the screen: Volume window](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_volume.png)

| No. | What | What it does |
|---|---|---|
| **1** | Devices | Choose the headset, the sound card or no sound; also the sound card's own volume. |
| **2** | Mute | Green = sound on, red = muted. The microphone has the same key. |
| **3** | Slider | Speaker volume 0 to 100. The value is remembered. |
| **4** | Meter | Level that goes to the sound card. |
| **5** | Microphone | With a microphone: its level (0-100 %, gain in dB), mute key, meter, VOX and the VOX threshold. |

## Transmit power

Tap the **TX POWER** tile: a slider from 0 to 100 % of the transmit range of the device.
The power is **remembered**, also after a restart: separately for the radio screen, the decoder
screen, DATV and each instrument, and for each kind of radio (first time: 0 %). Check it before you
transmit. The tile is dimmed when the device cannot transmit. When transmitting is disabled
the popup title says so: enable it in Settings > Transmit.

With a mouse: put the pointer on **VOLUME**, **TX POWER**, **SQL** or **GAIN** and turn the
wheel to change the value, without opening the slider.

### On the screen: TX POWER

![On the screen: TX POWER](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_power.png)

| No. | What | What it does |
|---|---|---|
| **1** | Title | Says so when transmitting is not allowed. Allow it in MENU > Settings > Transmit. |
| **2** | Slider | 0 to 100 % of what the radio can deliver. It starts at 0 %: nothing goes out until you raise it. |

## Transmit box

The box at the top right shows the transmit frequency:

- **TX simplex** (transmit = receive frequency), **TX shift +600.0 kHz** (repeater shift) or
  the split of a transverter profile (QO-100).
- Under the frequency: the mode and the CTCSS tone that is sent, "(transmit off)" when
  transmitting is disabled in the settings, or "this device cannot transmit".
- While transmitting: **TRANSMIT 0:12 / 3:00**, the time on the air and the transmit timeout.
- **Tap the box** to type the transmit frequency on the keypad; the shift becomes transmit
  minus receive frequency. With a transverter split profile (QO-100) the shift is set in that profile and
  the repeater shift does not count.
- In the spectrum an orange line marks the transmit frequency when it differs from the
  receive frequency, and while transmitting.

## Clock and device

The box under it shows the time and date (look: Settings > Station; a tap on the time opens the [world clock](World-clock)), your
callsign and locator, and the SDR in use ("stopped" when none runs). **Tap it** for the
device popup:

- the list of SDRs found (ADALM-Pluto, LimeSDR, HackRF One, RTL-SDR, demo source); choosing
  one opens it at once and is remembered for the next start. Without a choice the program starts
  with the first SDR it finds;
- **Start** / **Stop**: open or close the selected device;
- **Search again**: closes the device, searches for SDRs again (after plugging one in) and
  opens the selected one.

When the connection is lost (USB cable pulled out) a message appears and **no radio** is shown here. Plug
the radio in again and it starts by itself, with the same frequency, gain and mode. An ADALM-Pluto
needs about half a minute for that. Transmitting never starts again by itself. The program also waits
for a radio that is not ready yet when the program starts.

Does it say **Demo** (orange), no radio is in use: you see demo signals and nothing is really
transmitted. Without a choice of your own the program switches over as soon as there is a radio.

### On the screen: Station and radio box

![On the screen: Station and radio box](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_device.png)

| No. | What | What it does |
|---|---|---|
| **1** | List | The radios that were found. Choosing one opens it at once. |
| **2** | Stop / Start | Closes or opens the radio. |
| **3** | Search again | Looks for radios again, after you have plugged one in. |

## Spectrum and waterfall

- **Tap or drag** in the spectrum or the waterfall to move the red receive line there. The
  frequency is rounded to 100 Hz (1 kHz in WFM). When you let go, the line returns to the middle
  of the screen and the spectrum and waterfall move along, so you always see both sides of it. With
  a tuning knob, the mouse wheel or the keys this happens when you stop turning. While transmitting
  it waits until you receive again.
- The green band around the red line is the passband of the demodulator.
- The waterfall history shifts along, so old signals stay at their frequency.
- Drag the **border** between spectrum and waterfall (blue grip at the right) up or down to make one
  of them higher; both stay visible. Double tap = the normal place. It is remembered, separately for
  the decoder view.
- Under the waterfall: the frequency scale in MHz. In the spectrum: the level at the top and the
  bottom (dB), and at the right the span (the same value as on the **SPECTRUM** key) and the 10 dB
  between the grid lines. Tap that text for the next span: narrower each time, after 2 kHz the
  full width again.
- The colours follow the noise floor (automatic). A fixed range is set in Settings > Receive.
- Messages (errors, transmit stops, decoder hints) appear top left over the waterfall for a
  few seconds.

## Bar above the spectrum

- **CENTER** / **FIX**: CENTER (normal) puts the red line back in the middle. With FIX the
  picture stays where it is and only the line moves, until it reaches the edge.
- **HOLD**: freezes spectrum and waterfall (red); you still hear the radio. Tuning or another
  span ends it.
- **FAST** / **MID** / **SLOW**: speed of the waterfall. Slow shows more minutes; short signals
  stay visible.
- **REF**: shifts the level: + makes everything higher and brighter, - lower and darker.
- **AVERAGE**: off, 2, 4 or 8: a calmer spectrum. The waterfall is not averaged.
- **PEAK HOLD**: keeps the highest level at every frequency visible behind the spectrum.
  **CLEAR PEAK** starts again.
- **LINE** / **WHITE** / **COLOUR**: the look: a line, filled in white, or coloured by level. Also
  in Settings > Receive. The measuring instruments keep their own look.

All choices except HOLD are remembered. The decoder view has the same bar with
shorter names (AVG, PEAK, CLEAR); the choices are shared.

## Soft keys

Radio view, from left to right: **MODE**, **BAND**, **VOICE** (voice memories, in FM, AM, USB
and LSB when the device can transmit; otherwise empty), **DECODER**, **SPECTRUM**, **TRANSMIT**,
**MENU**. See [Voice memories](Settings-Transmit#voice-memories). In CW mode **SPECTRUM** becomes **CW KEYER** (see
[CW keyer](Transmit-apps#cw-keyer)). The decoder view has its own keys (see
[Decoders](Digital-modes)).

## Mode

Choose the demodulator: **Off**, **AM**, **FM** (narrow FM, also for transmitting with
CTCSS), **WFM** (broadcast FM), **USB**, **LSB** or **CW**.

### On the screen: MODE

![On the screen: MODE](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_mode.png)

| No. | What | What it does |
|---|---|---|
| **1** | Modes | Tap one; the window closes. Blue = in use. FM is narrow FM (amateur, PMR), WFM is broadcast FM. |

## Band

A list of bands and services with their usual mode: 160 m to 6 m, 4 m, FM broadcast,
Airband, 2 m, Marine VHF, 70 cm, PMR446 and 23 cm. A tap tunes to a usual frequency of that band and
sets the mode. The key shows the band you are in, from the [band plan](Transceiver#band-plan). With the
QO-100 profile it shows QO-100 NB or WB.

**Inside the band**: after a tap on a band you can tune from its beginning to its end, not further, and
transmitting outside it is refused (also with a repeater shift). At the edge a message appears. The limit is
gone after **Custom frequency...**, after holding a digit of the frequency and typing one, or when you choose a
frequency elsewhere in the band plan. The chosen band is blue in the list and is remembered. The limits are those of
IARU region 1, such as 144-146 MHz for 2 m; your own licence may allow less.

**Grey bands** cannot be chosen: the radio (with the transverter in use) cannot receive them.

**QO-100** (at the end, as the highest band) goes to the satellite and back in one tap, without opening the settings:

- **QO-100 SSB / CW**: the narrowband transponder, where you left it, the first time 10489.750 MHz USB.
- **QO-100 DATV**: opens the [DATV](DATV) screen for the wideband transponder.
- Any other band in the list leaves QO-100 again.

The program switches the [transverter profile](Settings-Transverter) along: QO-100 with the LNB,
converter and split set there, and for the other bands the profile you used before (none, or
Transverter A or B).

**Custom frequency...** (at the top) opens the [keypad](Keypad): type any frequency
and end with the unit, e.g. 145.6 **MHz**. The mode stays as it is.

A message appears when the radio cannot reach a frequency; it then stays where it was. An
ADALM-Pluto as sold works from 325 to 3800 MHz (so not on 2 m and 4 m), an extended one from 70 to
6000 MHz. HF needs a [transverter](Settings-Transverter).

**Band plan...** (at the top) opens all bands and services from 150 kHz to 6 GHz.

### On the screen: BAND

![On the screen: BAND](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_band.png)

| No. | What | What it does |
|---|---|---|
| **1** | Band plan... | All bands and services from 150 kHz to 6 GHz. |
| **2** | Custom frequency... | Type any frequency; no band limits any more. |
| **3** | Bands | Low to high. Tunes to the usual place of the band and keeps you inside it. Grey = the radio cannot receive it. |
| **4** | QO-100 | The satellite, SSB / CW or DATV. The converter settings switch along. |

## Band plan

The coloured strip between the waterfall and the frequency scale shows what the frequencies are
used for. The radio and the decoder view have it; the measuring instruments do not.

- Green = amateur radio, purple = broadcast, blue = aviation, blue-green = maritime, orange =
  licence-free (CB, PMR446, Wi-Fi ...), violet = mobile phone, grey-blue = satellites and space, red =
  time signals, grey = other services.
- A band that is narrow on the screen shows its own name (**40 m**). Zoom in (**SPECTRUM**) and
  its parts get a name: **40 m CW**, **40 m digital**, **40 m SSB**.
- **Tap the strip**: a list of everything in view, with the borders; what you tapped is marked. A tap
  on a line tunes to it and sets the mode. While a decoder runs only the frequency changes.
- **All bands and services...** (also **BAND** > **Band plan...**): choose a colour, then a band.
  Grey = outside the range of the connected radio. **QO-100** and **QO-100 TV** (green, at the end) take the
  converters of the [QO-100 profile](Settings-Transverter#lnb-for-qo-100) along, other bands switch them off again.
  The arrow in front of the title goes one step back, **Close** closes the window.

The standard plan is the one for Europe (ITU Region 1), with the amateur bands as used in Belgium. It is
for information: your licence decides where you may transmit, and the program does not stop you at
the border of a band. Other countries have other limits.

The plan is a text file, **bandplan.txt**, that you can change: see
[Settings > Receive](Settings-Receive#band-plan).

### On the screen: The band plan under the waterfall

![On the screen: The band plan under the waterfall](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_bandplan.png)

| No. | What | What it does |
|---|---|---|
| **1** | Green: amateur radio | The 2 m band with its parts. A name is shown where it fits; zoom in for more. |
| **2** | Other colour | Another service: here land mobile radio. Tap anywhere on the strip for the list. |
| **3** | BAND | Shows the band you are in. Tap > Band plan... = all bands and services. |

### On the screen: A tap on the band plan

![On the screen: A tap on the band plan](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_plan.png)

| No. | What | What it does |
|---|---|---|
| **1** | All bands and services... | Choose from the whole plan instead of what is in view. |
| **2** | One band | Name and borders; the frame has the colour of the service. Tap = tune to it, with its usual mode. |
| **3** | Blue | The place you tapped. |

### On the screen: All bands and services

![On the screen: All bands and services](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_plan_kinds.png)

| No. | What | What it does |
|---|---|---|
| **1** | Services | The colours are those of the strip. Tap one for its bands. |

### On the screen: The bands of one service

![On the screen: The bands of one service](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_plan_ham.png)

| No. | What | What it does |
|---|---|---|
| **1** | A band | Tap = tune to it, with its usual mode. Grey = outside the range of the connected radio. Scroll for more, QO-100 is at the end. |

## Pre-gain

The gain of the receiver itself, before the signal is digitised, in dB over the range of the
device. It is not the volume. The value is remembered.

Tap the **GAIN** label above the frequency for the slider; tap it twice quickly to go
straight to 0 dB. The label is red at 0 dB or less: weak signals are then easily missed.

### On the screen: GAIN

![On the screen: GAIN](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_gain.png)

| No. | What | What it does |
|---|---|---|
| **1** | Slider | More gain for weak signals, less when strong signals nearby cause trouble. |

## Broadcast FM: RDS and stereo

In mode **WFM** a bar at the bottom of the waterfall shows what the station sends about itself
(RDS): its name, the kind of programme, **TP** (a station with traffic news) or "traffic
announcement" while one is on the air, the station code (PI) and the radio text. Without RDS
there is no bar. A weak station needs some time before the name appears; a grey name means
that the data is no longer received.

The **STEREO** / **MONO** label chooses how you listen. Stereo needs a stronger signal: choose
mono when a weak station hisses. With **NR** or the notch filter on, the sound is always mono.

## Span

The width shown by the spectrum and the waterfall: 2 MHz (nearly everything the SDR
receives), 1 MHz, 500, 250, 200, 100, 50, 25, 20, 10, 5 or 2 kHz. The key, its list and the text at
the top right of the spectrum always show the same value. Narrower = really finer: the chosen part is measured
again with more detail, so narrow signals such as CW become sharp lines (at 10 kHz down to 10 Hz).

### On the screen: SPECTRUM

![On the screen: SPECTRUM](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_span.png)

| No. | What | What it does |
|---|---|---|
| **1** | Spans | The width of the picture. Narrower shows more detail. |

## Transmit (PTT)

**TRANSMIT** / **PTT** switches the transmitter on and off (the key turns red: **TX**).
Transmitting only works when it is enabled in Settings > Transmit and the device can
transmit (otherwise the key shows "no TX"). The transmit timeout of the settings always
applies; a controller button can also be push-to-talk.

## Switching off

Only on the Raspberry Pi: the red button with the power sign, next to the title of **MENU**. It
asks what you want; **Close** does nothing.

- **Restart the program**: only this program closes (transmitter off, settings saved) and starts
  again, in a few seconds. Handy when a sound card or headset no longer plays.
- **Restart the Raspberry Pi**: it starts again and the radio comes back by itself, in about a minute.
- **Switch off the Raspberry Pi**: it stops. Wait until its green light no longer flashes before you
  unplug the power supply. Pulling the plug without switching off can damage the SD card.

**Switching on again**: press the power button of the Raspberry Pi. A Raspberry Pi 5 has one; a
Raspberry Pi 4 only when your case or power supply has a switch. Without a button: unplug the power
supply and plug it in again.

A transmission stops at once and your settings are kept. While an update is being installed, switching
off has to wait.

## MENU

- **Settings**: station, transmit, receive, decoders, apps, controls, network, Bluetooth,
  transverter, about.
- **Spectrum analyser**, **Signal generator**, **Network analyser (VNA)**, **Power meter**,
  **Signal analyser**, **Radio tester**: the measuring instruments, each on its own screen.
- **DATV**: digital amateur television (QO-100).
- **DAB+ radio**: digital broadcast radio.

- [Spectrum analyser](Spectrum-analyser)
- [Signal generator](Signal-generator)
- [Network analyser (VNA)](Network-analyser)
- [Power meter](Power-meter)
- [Signal analyser](Signal-analyser)
- [Radio tester](Radio-tester)
- [DATV](DATV)
- [DAB+ radio](DAB-radio)

### On the screen: MENU

![On the screen: MENU](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_menu.png)

| No. | What | What it does |
|---|---|---|
| **1** | Settings | All settings, the tests and the updates. |
| **2** | Spectrum analyser | See all signals with their level. |
| **3** | Signal generator | Make a test signal, RF or audio. |
| **4** | Network analyser | Measure filters, cables and antennas. |
| **5** | Power meter | Measure the power of a signal. |
| **6** | Signal analyser | Frequency error, deviation, modulation quality. |
| **7** | Radio tester | Test a transceiver: transmitter, receiver and audio. |
| **8** | DATV | Digital amateur television. |
| **9** | DAB+ radio | Digital broadcast radio. |

## Audio output

The list of sound cards (**Devices** in the Volume window): **System default**, every output
device (the system's default marked "(default)") and **No sound**. The choice is remembered.

Above the list, **Sound card itself** is the own volume of the headset or sound card in use. Many
headsets start at about half: is the sound too soft at 100, raise this one. On the PC it is the
volume of Windows. It is remembered per sound card, and is only shown when the card has a volume. A USB headset or speaker
appears here once it is plugged in. When a sound card stops responding (a USB headset that
resets) the program closes it and opens it again as soon as it is back; a message shows this.

Is the chosen sound card not there, or is **System default** chosen, a Raspberry Pi takes a USB
headset by itself, also one that you plug in later. Your own choice takes over again when it is back.

## Squelch

The squelch threshold from -120 dB (left = off) to -20 dB. Below the threshold the audio
is muted. Decoders always get the signal before the squelch.

In mode **FM** the CTCSS tones are here too (in other modes they do nothing and are not shown):

- **Receive** (tone squelch): Off or a tone (67.0-250.3 Hz): the sound is only heard while the
  received signal carries this tone. The level above is then not used; it stays as you set it and
  counts again when you choose **Off**. The orange **TSQ** label shows that the tone squelch is on.
- **Transmit**: Off or one of the 50 standard tones, sent along with your voice; many
  repeaters need it.

The yellow line and triangle on the S/Po bar of the meter are the same threshold: put a finger
(or the mouse) on the meter and drag left or right. Fully left = off (grey triangle). A tap alone changes nothing. The line moves
when you change the gain, because the threshold belongs to the received level after the gain.

The decoder view has the same **SQL** field and line, **RX** (green = squelch open) and **TX** with
the transmit power: tap **TX** to set the power. Orange = ready to transmit, red = transmitting,
grey = 0 % or transmitting is disabled. The squelch
mutes the sound there too, but the decoder keeps decoding weak signals. With a LoRa decoder there
is no sound: **RX** then only shows that the signal is above the line.



### On the screen: SQL in mode FM

![On the screen: SQL in mode FM](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_squelch.png)

| No. | What | What it does |
|---|---|---|
| **1** | Slider | Fully left = off. Move it right until the noise just stops. |
| **2** | CTCSS Receive | Only open the sound for signals with this tone. |
| **3** | CTCSS Transmit | The tone sent with your voice. Many repeaters need it. |

## Memory channels

Soft key **MEMORY** (third key) opens the list of the 1000 memory channels. **Store** puts the
radio's current setting (frequency, mode, filter, split/duplex, tones, DTCS, DTMF code) in the chosen
channel, **Edit** changes every field and the channel's own name, **Move** gives it another number,
**Delete** empties it and **Go to** (or a tap on a used channel) recalls it. A channel with a digital
mode opens the right decoder screen. The key shows the channel in use; it disappears as soon as you
tune away. The list is the file `memories.csv` in the settings folder (CSV, `,` or `;`, decimals
with a point). D-STAR fields (DSQL, code, your call) are stored as a receive filter only.

The channels are kept in **groups** (like an Icom radio: "2m", "70cm", "23cm" ...). The bar above
the list chooses the group (arrows, or tap the name for the whole list) and has **New group**,
**Rename** and the bin to delete one. A tap on a channel uses it and closes the list; hold a channel
to choose it for **Edit**, **Move** or **Delete**. A new channel starts without CTCSS/DTCS.

On a new installation (and on an update of a device that has no memory channels yet) the program
puts lists of Belgian repeaters in: 23cm, 70cm, 2m, 70cm D-STAR and 2m repeaters. Channels you
already have are never changed by an update.

Next to the tuning step the chip with the channel name (at most 8 characters) shows the channel
in use: tap = the list, the mouse wheel over it = the previous / next channel of its group.
After it, in FM/AM/SSB with transmitting enabled, the chip with a note shows the chosen voice
memory: one tap sends it (a tap while it is sent stops it), a double tap opens the voice memory
window, the mouse wheel chooses another recorded memory.

### On the screen: MEMORY: memory channels

![On the screen: MEMORY: memory channels](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_memory.png)

| No. | What | What it does |
|---|---|---|
| **1** | Keys | Store the radio's setting, edit, move or delete the chosen channel, go to a number, backups. |
| **2** | Group | Previous / next group, tap the name for the list of groups; new group, rename, delete. |
| **3** | Channels | Tap = use the channel (the window closes), hold = choose it for Edit / Move / Delete. |

## Filters

The filter chip in the header (also in the decoder view for RTTY and digital voice) shows the
bandwidth in use, for example **500** (500 Hz) or **2.4K** (2.4 kHz); it sets the receive and the
transmit bandwidth. Each mode has three filters (1, 2, 3), each with its own bandwidth: the mouse
wheel over the chip switches between them, a tap opens the list of bandwidths, and a choice sets
the bandwidth of the filter in use. The standard bandwidths:

| Filter | SSB | CW | AM | FM, DV | RTTY |
|---|---|---|---|---|---|
| 1 | 3.0 kHz | 1.2 kHz | 9 kHz | 15 kHz | 2.4 kHz |
| 2 | 2.4 kHz | 500 Hz | 6 kHz | 10 kHz | 500 Hz |
| 3 | 1.8 kHz | 250 Hz | 3 kHz | 7 kHz | 250 Hz |

Bandwidths to choose from: SSB 1.5, 1.8, 2.0, 2.2, 2.4, 2.6, 2.7, 2.8, 3.0, 3.5 kHz; CW 100, 200,
250, 300, 400, 500 Hz, 1.2 kHz; AM 3, 5, 6, 6.5, 7, 9, 10, 15 kHz; FM 5.5, 6.5, 7, 10, 12.5, 15,
25 kHz. RTTY has fixed bandwidths. In FM the bandwidth also sets the transmit deviation (15 kHz =
5 kHz deviation, 10 kHz = 2.5 kHz, narrower = less, at least 1 kHz). Each mode remembers its own
filter and the bandwidth of each of its three filters; the other decoders keep their fixed filter.

### On the screen: The header in SSB

![On the screen: The header in SSB](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_main_ssb.png)

| No. | What | What it does |
|---|---|---|
| **1** | Filter | The bandwidth in use (2.4K = 2.4 kHz). Tap = list of bandwidths, mouse wheel = filter 1 / 2 / 3. |
| **2** | Step | Tap = list of tuning steps, mouse wheel = next / previous step. |
| **3** | Memory channel | Tap = the memory channels, mouse wheel = previous / next channel of the group. |
| **4** | Voice memory | Tap = send it, double tap = the voice memories, mouse wheel = another memory. |

### On the screen: The filter window

![On the screen: The filter window](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_filter.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bandwidths | Tap one: the filter in use gets this bandwidth, for receive and transmit. Blue = in use. |

## DTMF and 1750 Hz

The chip **DTMF** (FM, transmitting enabled) opens a keypad. The keys add to the code, **SEND**
transmits it with the chosen speed (50/100/200 ms per tone). Three codes can be kept: tap = use,
hold = store the code shown. **1750 Hz** transmits the repeater opening tone as long as you hold it
(at most 10 s). All the TX rules (enabled, timeout, power) apply. DTMF is not received.

## Backups

MENU > **Backups** exports the memory channels as a CSV file (folder on the PC, USB stick on the
Raspberry Pi) or imports one. An import is checked completely first: every error is listed with its
line and column, and nothing changes until you choose **Add** (same numbers are replaced) or
**Replace all channels**. The previous list stays as `memories.csv.before-import`.

### On the screen: Backups of the memory channels

![On the screen: Backups of the memory channels](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_backups.png)

| No. | What | What it does |
|---|---|---|
| **1** | Export | Writes all groups to a CSV file, on a USB stick or in a folder. |
| **2** | Import | Reads a CSV file of this program or of an Icom radio: as a new group, added, or replacing. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
