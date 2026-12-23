The main screen is the receiver and transmitter: at the top the frequency and the status, in
the middle the spectrum and the waterfall, at the bottom seven soft keys. With a decoder
active the screen switches to the decoder view (see [Decoders](Digital-modes)).

Every popup opened from this screen has a **?** button next to **Close** that opens the
matching part of this page. Tapping the dark area beside a popup also closes it.

## On the screen: The main screen, top half (FM on the repeater ON0LB)

![On the screen: The main screen, top half (FM on the repeater ON0LB)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_main.png)

| No. | What | What it does |
|---|---|---|
| **1** | Volume | Top line speaker, bottom line microphone. Tap = the Volume window. Mouse wheel on a line: that level. Double tap on a line: mute (red) / back. |
| **2** | TX POWER | Opens the slider for the transmit power, 0 to 100 %. |
| **3** | SQL | Squelch: silence when there is no signal. In FM also the CTCSS / DTCS tones. |
| **4** | TSQ / T | FM: orange TSQ = tone squelch on (here 131.8 Hz, from the memory channel); green T = the CTCSS tone heard. |
| **5** | GAIN | Gain of the receiver. Tap = slider, tap twice = 0 dB. |
| **6** | REV | Only with a repeater shift: listen on the repeater's input (swap receive and transmit). |
| **7** | NB | Noise blanker on or off, against pulses. |
| **8** | NR | Noise reduction on or off. |
| **9** | Filter | The receive filter (here 15 kHz). Tap = choose another width. |
| **10** | DTMF | FM with transmitting allowed: the DTMF keypad and the 1750 Hz tone. |
| **11** | RX | Only shows something: green = a signal opens the squelch, red TX = transmitting. In WFM a STEREO / MONO chip sits in this row. |
| **12** | Frequency | Tap a digit = that digit becomes the tuning step. Hold a digit = type a frequency. |
| **13** | Mode and step | Tap the step = list of tuning steps, mouse wheel over it = the next / previous step. |
| **14** | Memory channel | The channel in use (MEM = none). Tap = the memory channels, mouse wheel = previous / next channel. |
| **15** | Voice memory | FM, AM, SSB with transmitting allowed: tap = send the voice memory, double tap = record it. |
| **16** | Meter | S/Po: signal level on receive, transmit power on transmit; the yellow line is the squelch, drag left or right on the bar to set it. ALC and COMP: how many dB the transmit level control and the speech compressor hold back. |
| **17** | Transmit box | Transmit frequency (here the repeater's input, -7.6 MHz) and its CTCSS tone. Tap = type another one. |
| **18** | Clock | Opens the world clock. |
| **19** | Station and radio | Callsign and the SDR in use. Tap = choose, start, stop or search for a radio. |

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
| **12** | Waterfall | The signals of the last time, newest at the top. Tap or drag to tune. In WFM the RDS text of the station is shown at its bottom. |
| **13** | Band plan | What these frequencies are used for. Tap = a list to tune to. |
| **14** | MODE | The analog modes AM, FM, WFM, USB, LSB and CW, and below them the digital modes (decoders): RTTY, SSTV, FT8, APRS, DMR, MeshCore... |
| **15** | BAND | List of bands, the whole band plan, and typing your own frequency. |
| **16** | MEMORY | The memory channels, in groups. |
| **17** | VOICE | Voice memories (FM, AM, SSB). In CW this key is CW KEYER, in the other modes SPECTRUM (how much spectrum is shown). |
| **18** | TRANSMIT | Transmitter on and off. Works only when it is allowed in Settings > Transmit. |
| **19** | MENU | Settings, measuring instruments and DATV. |

## Frequency

- The large digits are the receive frequency (the red line in the spectrum). The underlined
  digit is the tuning step.
- **Tap a digit** (1 Hz up to 10 MHz): that digit becomes the tuning step. Tapping a higher
  digit opens the keypad.
- **Long press a digit**: type the frequency on the keypad (see [Keypad](Keypad)).
- **Mouse wheel** over the digits: tunes up or down in tuning steps.
- Under the frequency: the mode and the **tuning step** key. **Tap the step** for the list
  **Tuning step**: 1, 10, 50, 100, 500 Hz, 1, 2.5, 5, 6.25, 8.33 (air band), 9 (medium wave), 10,
  12.5, 20, 25, 50, 100 kHz, 1 MHz and 10 MHz. The mouse wheel over the step takes the next smaller
  or larger one. The step is remembered.
- A tuning knob (Icom RC-28) or the tune buttons of a controller move the frequency in
  tuning steps (speed and acceleration: Settings > Controls).
- With the QO-100 SSB / CW mode, tuning stops at the edge of the narrowband transponder (a
  message says so). To go elsewhere: **BAND**, or hold the digits and type a frequency.
- The **meter** to the right of it has three bars, as on a transceiver (a fourth, **SWR**, is not
  shown: these radios cannot measure the standing wave ratio):
  - **S/Po**: while receiving the S-meter, S1 to S9 and up to S9+60 dB (red scale above S9). While
    transmitting the output power (0 to 100 %, the lower scale): the power set with TX POWER, times
    what the modulation uses of it. FM and CW show the full value, SSB moves with your voice, AM
    rests at a quarter. It is calculated, not measured at the antenna.
  - **ALC**: in SSB, how much the ALC turns the signal down (0 to 20 dB). Within the red line
    (up to 10 dB) is normal; always far past it: turn the microphone down. Dark when the ALC does
    not work (receiving, AM, FM, CW, ALC off in Settings > Transmit).
  - **COMP**: in SSB with the speech compressor on, how much it compresses (0 to 20 dB).
  - The yellow line and triangle on the S/Po bar are the squelch threshold: drag on the meter
    to set it (see [Squelch](Transceiver#squelch)).

### On the screen: Tuning step (tap the step under the frequency)

![On the screen: Tuning step (tap the step under the frequency)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_step.png)

| No. | What | What it does |
|---|---|---|
| **1** | Steps | 1 Hz to 10 MHz, also 6.25, 8.33 and 9 kHz. The blue one is in use; the knob and the wheel tune in this step. |

## Status chips

The small labels above the frequency, from left to right:

- **SQL**: the squelch. **SQL off**, **SQL** (a threshold is set) or green **SQL open** when a
  signal opens it. Tap it for the squelch slider (see [Squelch](Transceiver#squelch)); the mouse
  wheel over it changes the threshold in steps of 1 dB.
- **T 88.5** (green): the CTCSS tone heard in FM. **TSQ 88.5** (orange): a tone squelch is
  set (tap **SQL** in mode FM) but its tone is not heard. **DTCS 023**: a DTCS code squelch (set
  with a memory channel); green when its code is heard, orange when not. A tap opens the squelch
  window too.
- **GAIN**: the gain of the receiver itself. Tap it for the slider, **tap twice** for
  0 dB, mouse wheel = 1 dB up or down. Red = 0 dB or less (see [Pre-gain](Transceiver#pre-gain)).
- **STEREO** / **MONO**: only in WFM. Tap it to choose. Green = the station is received in
  stereo, grey = no stereo signal, or mono chosen (see [Broadcast FM](Transceiver#broadcast-fm-rds-and-stereo)).
- **REV**: only shown when a repeater shift is set. Tap it to swap receive and transmit
  frequency (listen on the repeater input); blue = reversed.
- **NB** and **NR**: noise blanker and noise reduction. Tap to switch them on (blue) or off
  (grey). With a decoder active they show **NB-** / **NR-**: decoders always get the signal
  without them.
- **2.4K**, **500**: the filter bandwidth in use (not in WFM); blue = filter 1 or 3, grey =
  filter 2. Tap = the filter window, mouse wheel = the next filter; see [Filters](Transceiver#filters).
- **DTMF**: only in FM with a device that can transmit: the DTMF keypad and the 1750 Hz tone. It
  shows **DTMF TX** (red) while tones are sent.
- **RX** / **TX**: RX turns green when the squelch is open, TX (red) while transmitting.
- **REC m:ss** (red): only while the [IQ recorder](Transceiver#iq-recorder) records; a tap stops it.

Below the frequency: the mode, the tuning step (tap = list, mouse wheel = next / previous step),
the memory channel (**MEM** when none is in use) and, in FM, AM and SSB with transmitting allowed,
the voice memory (see [Memory channels](Transceiver#memory-channels)). The meter is on the right.

The decoder view shows the same top band, with the same chips and tiles.

## Volume

The volume tile (top left) has two lines: the **speaker** volume (0-100) and the **microphone**
level (0-100 %), each with a VU meter behind it. A line muted here turns red, the microphone with a
struck-out icon. When the headset's own mute button silences the microphone (many headsets then
deliver exact digital silence), only the icon turns red and struck out.

- **Tap** the tile: the Volume window (below).
- **Mouse wheel** over a line: changes that level (and unmutes it).
- **Double tap** on a line: mutes it; double tap again and it comes back at its last value. A
  short message says "Sound off" / "Sound on" or "Microphone off" / "Microphone on".
- No microphone: its line shows a grey "-".

The Volume window:

- **Devices**: the list of sound cards (see [Audio output](Transceiver#audio-output)). Next to it, **Out:**
  the sound card in use and **Mic:** the microphone in use ("none" when there is none).
- **Speaker**: the small square key in front of the slider mutes and unmutes (green = on, red =
  muted). The LED meter shows the level that goes to the sound card. The volume is remembered.
- **Microphone**: the same key and slider for the microphone level, the same setting as
  **Microphone gain** in [Settings > Transmit](Settings-Transmit#microphone). The slider runs from 0 to
  100 % with the gain in dB next to it: 1 % = -28 dB, 70 % = 0 dB, 100 % = +12 dB, 0 % = silent.
  The LED meter (green, yellow from -12 dBFS, red from -3 dBFS) shows what the transmitter
  would get; muting the microphone is not remembered after a restart. Without a microphone this
  part only says **Microphone: none (Settings - Transmit)**.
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
the popup title says so (**Transmit power (transmitting is disabled: MENU)**): enable it in
Settings > Transmit.

- **Double tap** the tile: the power goes to 0 % at once (the number turns red, like a mute); a
  second double tap brings back the power you had. Choosing a level with the slider also ends it.
- 0 % is always shown in red. Transmitting at 0 % sends nothing; a message says so.

With a mouse: put the pointer on the volume tile, **TX POWER**, **SQL**, **GAIN**, the filter
chip, the tuning step, the memory or voice memory chip, or the slider of an open window, and turn
the wheel to change the value, without opening anything. Over the frequency digits the wheel tunes;
elsewhere it scrolls a list, or tunes.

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
- Under the frequency: the tone that is sent in FM (**CTCSS 88.5** or **DTCS 023 N**, R =
  inverted), "(transmit off)" when transmitting is disabled in the settings, or "this device cannot
  transmit".
- While transmitting: **TRANSMIT 0:12 / 3:00** (red), the time on the air and the transmit timeout.
- At the right of the top line, small icons: **Wi-Fi**, **wired network** and **Bluetooth**.
  Green = connected (Bluetooth: blue = a device connected, white = on), grey = present but not
  connected or off; no icon = no such hardware. A tap on an icon opens its settings tab (Network
  or Bluetooth).
- **Tap the box** for the window **Transmit frequency**: under **Repeater shift (transmit)** the
  shifts None, -600 kHz, +600 kHz, -1.6 MHz, +1.6 MHz, -7.6 MHz, +7.6 MHz or **Custom...** to type
  one on the keypad (**Repeater shift (TX - RX)**, with "-" for a negative shift; a custom shift in
  use is shown under it). The same list is in the settings. Under **Transmit frequency**: **Type the
  transmit frequency...** on the keypad; the shift then becomes transmit minus receive frequency.
  With a transverter split profile (QO-100) the box only says "Split by the transverter profile:
  set TX there"; the repeater shift does not count then.
- Choosing a shift while **REV** is on first switches reverse off.
- In the spectrum an orange line marks the transmit frequency when it differs from the
  receive frequency, and while transmitting.

## Clock and device

The box under it shows the time and date (look: Settings > Station; a tap on the time opens the [world clock](World-clock)), your
callsign and the SDR in use ("stopped" when none runs). **Tap it** (beside the time) for the
window **Device**:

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
- The green band around the red line is the passband of the demodulator; the yellow outline in the
  spectrum is the shape of the filter in use (not in WFM).
- The waterfall history shifts along, so old signals stay at their frequency.
- Drag the **border** between spectrum and waterfall (blue grip at the right) up or down to make one
  of them higher; both stay visible. Double tap = the normal place. It is remembered, separately for
  the decoder view.
- Under the waterfall: the frequency scale in MHz. In the spectrum: the level at the top and the
  bottom (dB), and at the right the span (the same value as on the **SPECTRUM** key) and the 10 dB
  between the grid lines. Tap that text for the list of spans (as **SPECTRUM**); the mouse wheel on
  it steps through the spans (up = narrower).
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
- **REF +0 dB**: a tap opens the slider **Reference level**, -30 to +30 dB. It shifts the level:
  + makes everything higher and brighter, - lower and darker. Blue when it is not 0.
- **AVERAGE**: off, 2, 4 or 8 (each tap the next): a calmer spectrum. The waterfall is not averaged.
- **PEAK HOLD**: keeps the highest level at every frequency visible behind the spectrum.
  **CLEAR PEAK** starts again.
- **LINE** / **WHITE** / **COLOUR**: the look: a line, filled in white, or coloured by level. Also
  in Settings > Receive. The measuring instruments keep their own look.

All choices except HOLD are remembered. When the bar does not fit on two lines (a narrow
spectrum, the side panel open), the keys get shorter names (AVG, PEAK, CLEAR) and the least used
ones move under **•••**: a tap there lists them, a tap elsewhere closes the list. The choices are
the same in the radio and the decoder view.

### On the screen: Reference level (scope bar > REF)

![On the screen: Reference level (scope bar > REF)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_ref.png)

| No. | What | What it does |
|---|---|---|
| **1** | Slider | -30 to +30 dB: + makes spectrum and waterfall brighter and higher, - darker and lower. |

## Soft keys

Radio view, from left to right: **MODE**, **BAND**, **MEMORY**, **SPECTRUM**, an empty key,
**TRANSMIT**, **MENU**. Each key shows what is in use under its name (the mode, the band, the
memory channel, the span).

- In FM, AM, USB and LSB, when the device can transmit, **SPECTRUM** becomes **VOICE** (voice
  memories and VOX, see [Voice memories](Settings-Transmit#voice-memories)); under it "memories",
  "recording", "sending" or "VOX". The span is then chosen with the text at the top right of the
  spectrum.
- In CW mode it becomes **CW KEYER** ("memories", or "sending" while a memory goes out; see
  [CW keyer](Transmit-apps#cw-keyer)).
- **TRANSMIT** shows **PTT**, **TX** while transmitting, or "no TX" when the device cannot
  transmit (see [Transmit](Transceiver#transmit-ptt)).
- **MENU** shows **UPDATE** above it when an update is waiting (see [MENU](Transceiver#menu)).

Decoder view: **MODE**, **PRESET**, **MEMORY**, **TEXT** (clears the decoded text), **SPECTRUM**,
**TRANSMIT**, **MENU** (see [Decoders](Digital-modes#decoder-view)). With the CW decoder **TEXT** becomes
**CW KEYER**.

## Mode

The list starts with the **analog modes**: **AM**, **FM** (narrow FM, also for transmitting with
CTCSS), **USB**, **LSB** and **CW**. **CW** always runs with the [CW decoder](Decoder-CW): the decoded Morse
is on the **Decoder** page of the side panel, the keyer on its **Keyer** page. Under **Wideband**: **WFM** (broadcast FM). Under **QO-100**:

- **QO-100 SSB / CW**: the narrowband transponder, where you left it, the first time 10489.750 MHz USB.
- **QO-100 DATV**: opens the [DATV](DATV) screen for the wideband transponder.

The program switches the [transverter profile](Settings-Transverter) along (the LNB, converter
and split set there); a band in **BAND** outside QO-100 switches back to the profile used before. Grey =
the radio cannot reach it. Then **Digital TV and radio** (DATV, DAB+ radio) and the digital modes
(decoders), in groups: choosing one switches to the decoder view (see [Decoders](Digital-modes#choosing-a-decoder));
an analog mode goes back to the radio view. The mode or decoder in use is marked.

### On the screen: MODE

![On the screen: MODE](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_mode.png)

| No. | What | What it does |
|---|---|---|
| **1** | Analog modes | Tap one; the window closes. Blue = in use. FM is narrow FM (amateur, PMR), WFM is broadcast FM. |
| **2** | Digital modes | The decoders, grouped by kind: scroll down. Choosing one opens the decoder view. |

## Band

Your favourite bands, as keys. A tap only tunes to the band (to its tune frequency, else its middle)
and sets the span so that the band fits on the screen (at most 2 MHz). When the band has a **MODE**
(in **Band plans...**), that mode is set too (a decoder is left); with MODE "none" the mode stays as it is. The key shows the band you are in, from the [band plan](Transceiver#band-plan);
with the QO-100 profile it shows QO-100 NB or WB, and "-" outside every band. The band you are in is
marked in the list. Without favourites the window says "No favourites: mark bands with Band plans...".

Which bands are keys here is chosen in **Band plans...** (at the top): mark a band as favourite, see
[Band plans](Transceiver#band-plans). The standard favourites are 160 m to 4 m, FM broadcast, Airband, 2 m,
Marine VHF, 70 cm, PMR446 and 23 cm.

**Grey bands** cannot be chosen: the radio (with the transverter in use) cannot receive them. An
ADALM-Pluto as sold works from 325 to 3800 MHz (so not on 2 m and 4 m), an extended one from 70 to
6000 MHz. HF needs a [transverter](Settings-Transverter).

Any other frequency: hold a digit of the frequency and type it on the [keypad](Keypad). QO-100 is
under [MODE](Transceiver#mode).

### On the screen: BAND

![On the screen: BAND](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_band.png)

| No. | What | What it does |
|---|---|---|
| **1** | Band plans... | All bands and services from 150 kHz to 6 GHz, by category; the favourites (star) are the keys below. |
| **2** | Bands | The favourites. Tunes to the band with its span and usual mode. Grey = the radio cannot receive it. |

## Band plan

The coloured strip between the waterfall and the frequency scale shows what the frequencies are
used for. The radio and the decoder view have it; the measuring instruments do not.

- Every category has its colour: as standard green = amateur radio, purple = broadcast, blue = aviation,
  blue-green = maritime, orange = licence-free (CB, PMR446, Wi-Fi ...), violet = mobile phone, grey-blue =
  satellites and space, red = time signals, grey = other services. Colours and categories can be changed
  in [Band plans](Transceiver#band-plans).
- A band that is narrow on the screen shows its own name (**40 m**). Zoom in (**SPECTRUM**) and
  its parts get a name: **40 m CW**, **40 m digital**, **40 m SSB**.
- **Tap the strip**: the window **Band plan at 145.500 MHz** with a list of everything in view, with
  the borders; what you tapped is marked. A tap on a line tunes to it, as a key in **BAND**.
  **Band plans...** at the top opens the editor.
- The strip can be switched off in [Settings > Receive](Settings-Receive#band-plan).

The standard plan is the one for Europe (ITU Region 1), with the amateur bands as used in Belgium. It is
for information: your licence decides where you may transmit, and the program does not stop you at
the border of a band. Other countries have other limits.

The plan is kept with your settings: see [Settings > Receive](Settings-Receive#band-plan).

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
| **1** | New category | A service of your own, with its colour. |
| **2** | Categories | Tap one to see, change, add or delete its bands. |

### On the screen: The bands of one service

![On the screen: The bands of one service](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_plan_ham.png)

| No. | What | What it does |
|---|---|---|
| **1** | New band | Adds a band to this category. |
| **2** | Name, colour, delete... | The name and colour of the category, or delete it. |
| **3** | A band | Tap = change it. The star makes it a favourite: a key in the window BAND. |

## Band plans

**BAND** > **Band plans...** changes the band plan on the screen:

- **Categories**: each key has the colour of its category in the strip; a tap opens the bands of a category. **New category** adds one. In a category,
  **Name, colour, delete...** renames it, gives it another colour in the strip (at once, no Save needed; the cross = no colour, only the names; the pencil = an own colour: a tap or a drag in the field picks the hue (across) and the saturation (down), the bar next to it the brightness; or type #RRGGBB, move the sliders for red, green and blue or tap a basic colour, then **OK**) or deletes it with all
  its bands (tap **Delete** twice). The last category stays.
- **Bands**: the list shows every band and part of a band of the category, by frequency. The star left in a key
  turns the favourite on or off at once (gold = a key in the window **BAND**); a darker key = a part inside a wider band. **New band** adds one.
- **A band**: name, lower and upper edge, the frequency a tap tunes to (between the edges), **MODE**
  (none, AM, FM, WFM, USB, LSB or CW), its category and **Favourite**. Only MODE may stay at none; the
  other fields must be filled in. **Favourite**: tap the star, gold = a key in the window **BAND**. **Save** stores it at once;
  **Delete** (twice) removes it.

The names are kept in English and Dutch; you change the one of the language in use. The band plan is in the
backup of the settings database (see [Backups](Transceiver#backups)).

### On the screen: Band plans (BAND > Band plans...)

![On the screen: Band plans (BAND > Band plans...)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_bandplans.png)

| No. | What | What it does |
|---|---|---|
| **1** | New category | A category of your own, with its colour. |
| **2** | Categories | Tap one to change, add or delete its bands. |

### On the screen: The bands of a category

![On the screen: The bands of a category](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_bp_cat.png)

| No. | What | What it does |
|---|---|---|
| **1** | &lt; | Back to the categories. |
| **2** | New band | A band of your own: name, edges, tuning frequency, mode. |
| **3** | Name, colour, delete... | Change the category itself. |
| **4** | Bands | Tap = change the band. The star = favourite: a key in the window BAND. |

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
the top right of the spectrum always show the same value: tap that text for the list, or turn the mouse
wheel on it. Narrower = really finer: the chosen part is measured again with more detail, so narrow
signals such as CW become sharp lines (at 10 kHz down to 10 Hz).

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

Outside the transmit bands (your licence, kept in the database) the key stays, but **PTT** is
red and struck through: it does not transmit, a tap only says why (the transmit frequency, with
the shift, lies outside the bands).

- With a LoRa decoder (MeshCore, Meshtastic, LoRa) **TRANSMIT** does not key the transmitter: it
  opens the window to send a message (see [Sending a group message](MeshCore#sending-a-group-message)).
- When you start transmitting but nothing would be heard, a message says why: the demo source
  ("Demo: nothing is really transmitted"), **TX POWER** at 0 %, or no microphone in use.

## Side panel

In CW, and for every decoder, a panel slides in from the right over the height of the spectrum
and waterfall, between the top band and the soft keys (both always stay). On its left edge are the **lips** (vertical tabs), one per page:

- **Decoder** (decoders only): audio scope, picture and the decoded text. A number on the lip
  (not in CW) counts new lines while another page is shown or the panel is closed.
- **Keyer** (CW): the eight memories, Stop and the paddles (or the straight key). The **CW KEYER**
  key opens and closes this page.
- **Settings**: the settings of this mode or decoder (keyer, FT8/FT4, WSPR, RTTY, JS8, DMR, C4FM,
  LoRa). A change works at once; a decoder starts again with it when you let go.

A decoder opens with its panel out (the first time at 45 % of the width); the CW keyer of the radio
view starts closed. A page longer than the panel scrolls (scroll bar at the right).

Tap a lip to open its page; tap the open lip (or the arrow under the lips) to close the panel.
Drag a lip (or the strip of lips) sideways to change the width: the panel follows your finger,
from a quarter to three quarters of the screen, and stays where you let go. Each
mode and decoder remembers its page, width and whether the panel was open. With the panel open,
the keys above the spectrum use two lines; what does not fit is under **•••**.

## Switching off

Only on the Raspberry Pi: the red button with the power sign, next to the title of **MENU**. The
window **Switch off or restart?** asks what you want; **Close** does nothing. When it does not work, the
window says so with the reason.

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

- **Settings**: the settings window with its tabs (see [Settings](Settings)).
- **Update** with the version number: only when an update is waiting; it opens the window that
  asks whether to install it (see [Update](Settings-Update)). The **MENU** key then shows
  **UPDATE**.
- Under **Measuring instruments**: **Spectrum analyser**, **Signal generator**, **Network analyser
  (VNA)**, **Power meter**, **Signal analyser**, **Radio tester**, **Wi-Fi scanner**, **Antenna
  analyser** and **EMI receiver**, each on its own screen.
- Under **Recording**: **IQ recorder** (see [IQ recorder](Transceiver#iq-recorder)).
- On the Raspberry Pi the red power button next to the title (see [Switching off](Transceiver#switching-off)).

DATV and DAB+ radio are in the [MODE](Transceiver#mode) list.

- [Spectrum analyser](Spectrum-analyser)
- [Signal generator](Signal-generator)
- [Network analyser (VNA)](Network-analyser)
- [Power meter](Power-meter)
- [Signal analyser](Signal-analyser)
- [Radio tester](Radio-tester)
- [Wi-Fi scanner](Wi-Fi-scanner)
- [Antenna analyser](Antenna-analyser)
- [EMI receiver](EMI-receiver)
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

The window **Audio output (now: name)** (**Devices** in the Volume window) lists the sound cards:
**System default**, every output device (the system's default marked "(default)") and **No sound**.
A tap chooses one; **Cancel** keeps the one in use. The choice is remembered.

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

The window **Squelch (left = off)** opens with a tap on **SQL** or on the tone chip. In mode **FM**
the CTCSS tones are here too (in other modes the window only says "CTCSS tones: only in mode FM"):

- **Receive** (tone squelch): Off or a tone (67.0-250.3 Hz): the sound is only heard while the
  received signal carries this tone. The level above is then not used; it stays as you set it and
  counts again when you choose **Off**. The orange **TSQ** label shows that the tone squelch is on.
- **Transmit**: Off or one of the 50 standard tones, sent along with your voice; many
  repeaters need it.
- A tone chosen here replaces a DTCS code of a memory channel.

The yellow line and triangle on the S/Po bar of the meter are the same threshold: put a finger
(or the mouse) on the meter and drag left or right. Fully left = off (grey triangle). A tap alone changes nothing. The line moves
when you change the gain, because the threshold belongs to the received level after the gain.

The decoder view has the same top band, so the same **SQL** chip, meter line and **RX** (green =
squelch open). The squelch mutes the sound there too, but the decoder keeps decoding weak signals.
With a LoRa decoder there is no sound: **RX** then only shows that the signal is above the line.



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
**Delete** empties it. A tap on a used channel recalls it; hold a channel to choose it for Edit,
Move or Delete. The keys and the groups stay at the top, only the list scrolls. A channel with a digital
mode opens the right decoder screen. The key shows the channel in use; it disappears as soon as you
tune away. The list is kept in the settings database (and so in its [backup](Transceiver#backups)).
D-STAR fields (DSQL, code, your call) are stored as a receive filter only. A channel cannot be
recalled while transmitting.

The list shows per channel: number, name, frequency, mode, the duplex or split and the tones. After
the used channels there is one empty place, "(empty) - Store puts the radio's setting here".

- **Store**: takes the radio's setting into the chosen channel (or the first free one) and opens the
  editor, so that you can give it a name. Nothing is kept before **Save**. Storing over a used
  channel keeps its name, DTMF code and D-STAR fields.
- **Edit**: the editor of the chosen channel (with an empty place chosen: the same as **Store**).
- **Move**: type the new number (1 to 1000) on the keypad; a channel already there swaps places with it.
- **Delete**: asks once more ("Delete channel 12 (name)" or **Cancel**).
- Without a chosen channel **Move** and **Delete** only say "Choose a channel first".

The editor (title **Channel 12**, **Cancel** and **Save** at the top):

- **NAME**: **Name**, at most 24 characters (a tap opens the keyboard; the chip under the frequency
  shows the first 8, or CH 12 without a name).
- **FREQUENCY**: **Frequency** (keypad), **Mode** (a list: **Voice (radio screen)** FM, AM, WFM,
  USB, LSB, CW; **Own screen** DAB+ and DATV; then every decoder by group), **Filter** 1, 2 or 3
  with its bandwidth (not for WFM, DAB+ and DATV), **Split** OFF / ON. Without split: **Duplex**
  OFF, -DUP or +DUP and **Offset** (keypad); with split: **Transmit frequency** (keypad). The grey
  line "Transmits on ..." shows the result.
- **TONE / TSQL / DTCS (FM)**: **Tone mode** OFF, TONE (send the repeater tone), TSQL (send and
  listen for the TSQL tone), DTCS (send and listen for the code), DTCS(T), TONE(T)/DTCS(R),
  DTCS(T)/TSQL(R) or TONE(T)/TSQL(R); **Repeater tone** and **TSQL tone** (the 50 CTCSS tones),
  **DTCS code** (the standard codes) and **DTCS polarity** (Both N, TN-RR, TR-RN, Both R: normal or
  reversed for transmit and receive). Fields the tone mode does not use are grey.
- **DIGITAL (D-STAR, receive)**, only for a D-STAR channel: **Squelch** OFF, DSQL (only your call)
  or CSQL (only the code), **Code** 0-99 and **Your call** (CQCQCQ = everybody).
- **DTMF**: **DTMF code** of this channel (0-9, *, #, A-D); it appears in the
  [DTMF](Transceiver#dtmf-and-1750-hz) window.

The channels are kept in **groups** (like an Icom radio: "2m", "70cm", "23cm" ...). The bar above
the list chooses the group (arrows, or tap the name for the whole list) and has **New group**,
**Rename** and the bin to delete one. The group list shows each group with its number of channels.
A group name has at most 16 characters; there are at most 100 groups. Deleting a group asks once
more and removes its channels too; the last group cannot be deleted. A tap on a channel uses it and
closes the list; hold a channel to choose it for **Edit**, **Move** or **Delete**. A new channel
starts without CTCSS/DTCS.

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

### On the screen: Memory groups (MEMORY > tap the group name)

![On the screen: Memory groups (MEMORY > tap the group name)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_mem_group.png)

| No. | What | What it does |
|---|---|---|
| **1** | Groups | Tap a group to show its channels; the number is how many channels it holds. |

### On the screen: Channel editor (MEMORY > hold a channel > Edit)

![On the screen: Channel editor (MEMORY > hold a channel > Edit)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_mem_edit.png)

| No. | What | What it does |
|---|---|---|
| **1** | Name | Up to 16 characters, shown instead of MEM. |
| **2** | Frequency and mode | Receive frequency and mode of the channel. |
| **3** | Filter, split | Filter width; split = its own transmit frequency. |
| **4** | Duplex and offset | Repeater shift: -DUP or +DUP with the offset. Below (scroll): tones (TONE/TSQL/DTCS), D-STAR fields and the DTMF code. |
| **5** | Cancel / Save | Save keeps the changes; Cancel forgets them. |

## Filters

The filter chip in the header (also in the decoder view for RTTY and digital voice) shows the
bandwidth in use, for example **500** (500 Hz) or **2.4K** (2.4 kHz); it sets the receive and the
transmit bandwidth. Each mode has three filters (1, 2, 3), each with its own bandwidth: the mouse
wheel over the chip switches between them, a tap opens the window **Filter (USB)** with the list of
bandwidths (**Bandwidth (receive and transmit):**), and a choice sets the bandwidth of the filter in
use (it stays open, so you can try several). For RTTY the window has three keys, one per filter
with its fixed bandwidth: a tap chooses that filter. The standard bandwidths:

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

The chip **DTMF** (FM, a device that can transmit) opens the window **DTMF and 1750 Hz (FM)**:

- Left: the code that will be sent (at most 24 characters), the backspace key, and the keypad 0-9,
  A-D, * and #. The keys add to the code.
- **Codes (tap = use, hold = store the code above)**: the DTMF code of the memory channel in use
  (when it has one) and **Code 1** to **Code 3**. A tap puts that code in the field; holding a
  code key stores the code shown in it ("DTMF code stored").
- **Speed**: 50, 100 or 200 ms per tone (remembered).
- **1750 Hz (hold)**: transmits the repeater opening tone as long as you hold it (at most 10 s).
- **SEND**: transmits the code. The chip shows **DTMF TX** (red) meanwhile.

All the TX rules (enabled, timeout, power, transmit bands) apply; a message says why nothing was
sent. DTMF is not received.

### On the screen: DTMF and 1750 Hz (FM, tap the DTMF chip)

![On the screen: DTMF and 1750 Hz (FM, tap the DTMF chip)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_dtmf.png)

| No. | What | What it does |
|---|---|---|
| **1** | Code | What you typed; the arrow key removes the last sign. |
| **2** | Keypad | 0-9, *, # and A-D. |
| **3** | Code 1-3 | Tap = put this code in the field; hold = store the code that is in the field. |
| **4** | Speed | Length of each tone: 50, 100 or 200 ms. |
| **5** | 1750 Hz | Transmits the repeater opening tone as long as you hold it. |
| **6** | SEND | Transmits the code. |

## Backups

**Settings database** (top of Settings > tab **Backups**): a copy of the whole database
`pluto_radio.db` with everything you set (settings, memory channels, band plan, logbook, DAB stations,
instrument settings and calibrations), called `pluto-settings-&lt;date>-&lt;time>.zip` (UTC, a ZIP file with `pluto_radio.db` in it).

**Also in the backup**: switch on which of your own files go in the same ZIP file besides the database: **Service log**
(on unless you switch it off; a copy of `log/debug.log` and its older parts, for help with a problem later; a restore never
writes it back), **Received pictures (SSTV, WEFAX)** (`pictures/*.png`), **Voice messages**,
**Own waveforms (function generator)** (the `.csv` files), **IQ recordings** and **DATV recordings**. Each line shows how many
files there are now and their size. The database is always in it. Recordings can be gigabytes: the archive is written
straight to the destination as it is made (nothing is copied on the SD card first), takes longer and needs that room there.
A FAT32 stick holds at most 4 GB per file: use exFAT or NTFS for large backups.

- **Back up now**: makes one at once; a small window shows what it does (copy, compress, write, remove old ones)
  with a bar. Next to the button: when the last one was made, and why the last attempt failed.
- **Automatically**: off, every day, every week or every month, **Which day** (a weekday for every week, day 1-28
  for every month), **At** the chosen hour (the time of the clocks). Was the computer off then, the backup is made as
  soon as it is on again. A failed one is tried again an hour later.
- **At start-up, when one is overdue**: at start-up the program first looks whether a backup is due; if so it makes
  it before the radio starts, on the welcome screen with a bar.
- A destination where **nothing moves for 30 seconds** (a stick that does not mount, a NAS that is off) is given
  up with a message; the program goes on (also at start-up). A large backup may take longer, as long as it moves.
  The window shows how many MB are done.
- **Password on the ZIP file**: optional. Without one anyone with the file can read your settings (also the
  password of the network server and LoRa keys). It is kept hidden in the database, as every password there. **Restore...** uses it, and asks
  for the password when a backup has another one. Keep it well: without it the backup cannot be restored. Windows
  Explorer, 7-Zip and others open such a ZIP file with the password too.
- **Keep at most**: 3 to 20 backups (typed in) at the destination; after a new one the oldest are removed. Not on a Windows share
  (`smb://`): curl cannot list or remove files there.
- **Where to**:
  - **USB stick or external disk** (Raspberry Pi): the first USB stick or USB hard disk (FAT32, exFAT, NTFS or ext4).
  - **This device (SD card)** (PC: **This computer**): a fixed folder, `backups` next to the settings (Raspberry Pi:
    `~/.config/pluto_radio/backups`; shown under the choice). Handy, but **not ideal**: the backups are on the same SD
    card (or disk) as the settings, so when it breaks they are gone too. Copy one to a USB stick or NAS now and then.
  - **Folder** (PC only): **Choose...** any folder, also a NAS (`\\server\share`) or an external disk; none chosen = the
    program's own `backups` folder. The folder is shown under the choice.
  - **Network server (NAS)** (Raspberry Pi): **Server address** `smb://server/share/folder` (a Windows share,
    most NAS), `ftp://server/folder` or `sftp://server/folder`, with **User name** and **Password** of that server.
    The password stays in your database; it never appears in the log or a service report.
- **Restore...**: lists the backups found where **Where to** points (newest first; a Windows share cannot be
  listed: there only the last backup made from here is offered). On a PC **Other file...** opens any `.zip` or `.db` file.
  A backup on the stick or the server is fetched first (with a bar; it needs that room on this device). When the backup holds
  files too, you choose what to restore: **Settings (the database)** and each kind of file in it. Files with the same name
  are replaced, other files stay. The settings database is checked first: a damaged file, a file that is not a backup of these settings or one of a newer
  version of the program is refused. After **Restore and restart** the program restarts with it; everything set
  now (settings, memory channels, band plan, logbook, ...) is replaced. The current state is kept: it is the first
  entry of the list next time, **The state before the last restore**, to go back.

### Export / import (CSV)

Under the backup, **Export / import (CSV)** writes or reads the **Memory channels** or the **Band plan** as one CSV
file, to edit in a spreadsheet or to take to another radio.

- **Export...**: on the Raspberry Pi to the USB stick (`pluto-memories-&lt;date>-&lt;time>.csv` or
  `pluto-bandplan-&lt;date>-&lt;time>.csv`), on a PC to a folder you choose. The line under the buttons says where it went.
- **Import...**: on the Raspberry Pi you choose a CSV file on the USB stick, on a PC any file. The whole file is
  checked first and the result is shown under the buttons: how many lines are correct, and each error or warning with
  its line and column. **Nothing changes before you choose.** Memory channels (only the correct lines are taken over):
  **Add (same group and number are replaced)**, **Replace all groups**, or **As new group "&lt;file name>"** (at most 100
  groups); the old list is kept as `memories.csv.before-import` in the settings folder. Band plan: a file with any error
  is refused; a correct one is taken over with **Replace the band plan** (the old one: `bandplan.txt.before-import`), or
  **Cancel**.

### On the screen: Settings tab Backups

![On the screen: Settings tab Backups](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_backups.png)

| No. | What | What it does |
|---|---|---|
| **1** | Back up now | Makes a backup at once; next to it: when the last one was made, or why it failed. |
| **2** | Restore... | Puts a backup back: choose the place and the file. |
| **3** | Also in the backup | Which of your own files go in the same ZIP file besides the database, with their number and size. |

## IQ recorder

MENU > IQ recorder records the raw IQ signal around the red line, for looking at it again later.
The line at the top says at which frequency it records.

- **Bandwidth**: from the whole picture (about 1.6 MHz, 8 MB/s) down to 12 kHz. The list shows how much
  disk space a minute takes. The Pi's SD card has little room: choose a narrow bandwidth, or copy
  recordings to a USB stick and delete them.
- **At most**: 1 min, 5 min, 15 min, 1 h or **until the disk is full**; the recording stops by itself
  after this time. It always stops before the disk is full, and a message says why it stopped.
- **Save to**: where recordings go.
  - **Internal SD card** (Pi): at most 100 MB per recording (12 s of the whole picture, 6.5 min at
    64 kHz), and only one: the next recording replaces it. The orange line says so, and which
    recording **Record** will replace; afterwards a message names the recording that was replaced.
    On a PC: **This computer**, without these limits.
  - **USB: name (type, size)**: a USB stick or an external hard disk / SSD (FAT, exFAT, NTFS or ext4).
    The recordings go in its folder `pluto-iq`, only limited by the free room. The refresh button
    finds a disk plugged in later. **Eject** (Pi) writes everything out: pull the disk out only after
    "The disk can be pulled out now". A chosen disk that is not plugged in stays chosen ("not connected").
- **Record** starts, **Stop** (red while recording) ends the recording. The window may be closed
  meanwhile: the radio and decoder screens then show a red **REC m:ss** next to RX/TX; a tap on it
  stops the recording too. While recording, the line shows the length, the size, the free space and the
  samples lost because the disk was too slow (normally 0); otherwise it shows the free space, how long
  that lasts at this bandwidth, and the folder. **Save to** cannot be changed while recording.
- Recordings are SigMF files (`.sigmf-data` with 16-bit IQ, `.sigmf-meta` with frequency, sample rate,
  time, device and gain), in the folder `iq` next to the settings. GNU Radio, inspectrum, SDR++ and
  Universal Radio Hacker read them too.
- The list under it shows the recordings of the chosen place (at most 30, newest first): name, size,
  length, frequency and sample rate, "(cannot be read)" for a damaged one, or "No recordings yet.".
- **Play**: the recording becomes the receiver, played in real time in a loop. The radio view,
  the decoders and the measuring instruments that receive (spectrum analyser, signal analyser,
  power meter) then work on it. You can tune within the recorded band. Transmitting is not possible.
  **Back to the radio** returns to the device you had before.
- **USB** (Pi): copies the recording to the first USB stick. A FAT stick holds at most 4 GB per file.
- **Delete** (bin): hold the button.

### On the screen: IQ recorder (MENU > IQ recorder)

![On the screen: IQ recorder (MENU > IQ recorder)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_iqrec.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bandwidth | How wide the recording is, with the size per minute. |
| **2** | At most | Longest recording, up to until the disk is full. |
| **3** | Save to | Where the files go; the round arrow looks again for USB sticks. |
| **4** | Record / Stop | Starts and stops the recording (SigMF files). |
| **5** | Room and list | Free room, how long that lasts, and the recordings made. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
