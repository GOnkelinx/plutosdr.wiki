## 0.1.24

*2026-12-24*

- Display (Raspberry Pi touch screen): brightness setting and automatic dimming when nobody touches the screen (settings tab Station, under Screen rotation). Dimmed can also be Off (screen dark). The first tap on a dimmed screen only wakes it.
- QO-100 DATV receive: the channel keys < Ch / Ch > go round through the stations in the wideband spectrum (BATC, or without internet the own sweep through the SDR); with no station in it, through every narrow channel N1 - N14.
- QO-100 DATV transmit: the channel keys < Ch / Ch > step through the transmit memories; without any, through the free narrow channels N1 - N14 (busy ones in the BATC spectrum are skipped).
- DATV transmit: sound as AAC (default; 24-48 kbit/s depending on the symbol rate, more room for the picture) or MP2 as before. Picture size and frame rate no longer change with the symbol rate; the status warns when the bit rate is very low for them. A new installation starts with 960x540 at 15 fps (your own choice is kept).
- DATV transmit: the automatic video bit rate uses more of the transport stream (85 % instead of 75 %, minus the sound), for H.264 and H.265.
- DATV test pictures: texts are drawn with real fonts: any character (lower case, accents, other scripts, emoji), smooth edges; the LED ticker keeps its dots.
- Raspberry Pi: serial ports and cameras are no longer handed on to helper programs (a USB serial device could stay busy while the BATC chat ran); the automatic GPS search leaves the ports of the ADALM-Pluto and of Nordic nRF52 dongles alone.

## 0.1.23

*2026-12-24*

- LimeSDR Mini (v1.x and 2.0): the instruments use its own range (10 MHz - 3.5 GHz) instead of the LimeSDR USB range.
- LimeSuiteNG's SoapySDR module (driver limesuiteng) comes with the package as a spare driver for LimeSDR devices;
  a LimeSDR that LimeSuite also finds is listed once. udev rules for the LimeSDR are now part of the package.

## 0.1.22

*2026-12-23*

- **QO-100 DATV: tuning on the right frequency.** A tap on a station in the wideband spectrum tuned to the raw centre of BATC's coarse spectrum (often 10-30 kHz off, enough for "No lock"). It now tunes to the frequency of the station's label: the band plan channel when the station sits close to one, else the 12.5 kHz (25 kHz from 700 kS/s) grid.
- **QO-100 DATV: < Ch / Ch >** without memory channels go to the next station in the wideband spectrum, with its own frequency and symbol rate (they kept the old symbol rate before).
- Tip when no station is received: Dish finder > BEACON **WB DATV**. Around 0 dB means the wideband (horizontal polarisation) does not arrive: check the LNB output, LNB type under Transverter and the skew. "Let the Pluto modulate" (F5OEO firmware) changes the Pluto's sample rate, also for the receiver.

## 0.1.21

*2026-12-23*

- QO-100 dish finder: in QO-100 DATV, receive side panel Settings > Channel > Dish finder... Azimuth, elevation, LNB skew and distance from your position, a beacon meter with tone to peak the dish, and the LNB rotation.
- Help and online manual completed: every screen, option and sub-screen described; all pages in the contents; new pictures with numbers (dish finder, Wi-Fi scanner, antenna analyser, EMI receiver, test pictures, SDR firmware).
- Back keys: the firmware windows and the DAB+ screen now have "Back".
- ADS-B, AIS, DRM and the other IQ decoders no longer refuse PTT as if they were LoRa; LoRa-APRS no longer opens the Meshtastic settings.
- The ? of FST4W, ATIS, 406 MHz beacons, Horus and the QO-100 beacons opens their own help section.
- Demo source: the made-up antenna for the antenna analyser now has a correct resonance curve.
- Settings > Backups: CSV export and import of the memory channels and the band plan are back (under the database backup).
- Demo source: a QPSK station (10 kBd) at 144.350 MHz, for trying the digital modulation analyser without hardware.

## 0.1.20

*2026-12-23*

- **Test picture editor**: the text's **Style** (plain, news bar, LED ticker) and **Running text** now sit right under the text, side by side: everything of the text fits without scrolling.
- **Back** at the top of the test pictures and the editor (instead of "< Transmit" and "< Pictures"). The key "Place the texts..." is gone: tap the larger picture or the pen on a picture.
- Scroll bars never cover texts or switches any more, on every screen.
- **Own colours** for the texts and their background (the pen at the end of the rows opens the colour picker); a background colour for every style, also transparent; the news bar and LED band can change colour.
- **Texts on the camera picture**: the same texts as on the test pictures (tile **Camera** in the test pictures, key under **Source** when a camera transmits).
- **DATV / QO-100 DATV**: the speaker / microphone tile of the radio screen at the top left (tap = Volume window, double tap = mute); the microphone level and mute now also apply to the DATV sound. The signal information is in the line on the picture (after "tap = full screen"); the key "Band plan + spectrum..." is now **Choose channel...**; a DATV transmit timeout of its own (Settings > Transmit, Never up to 24 h); the processor load in both modes.

## 0.1.19

*2026-12-23*

- **DATV keys at the bottom**, as in the other modes: the two channel keys first, then **VIEW** (receive: picture or mosaic, each tap switches) or **SOURCE** (transmit: test pictures or camera, each tap switches), **TRANSMIT** where PTT is on the transceiver screen, and **Back** last (it replaces "< Transceiver" at the top). While on air TRANSMIT shows STOP in both views and **Back does not work**: stop transmitting first.
- **Memory channels for DATV**, separate for receive and transmit, made in **Band plan + spectrum** (from the receive view for receive, from the transmit view for transmit). With memory channels the channel keys step through them, also when nobody is on them; without, the receive keys go to the next occupied channel as before. The transmit channel keys only use the transmit memory channels (grey when there are none) and also work on air: the transmission stops and restarts on the new channel. The buttons "Receive here" / "Transmit here" are gone from that page.
- **Busy channel guard** (QO-100 DATV): you cannot transmit on a channel where BATC's wideband monitor shows another station, taking the bandwidth of both signals into account. The key then reads **CHANNEL IN USE** and a tap says which signal. Without BATC's monitor (no internet) there is no guard.
- **Your transmit channel in red** in the spectrum under the receive picture.
- **Test picture editor**: a separate screen to place callsign, clock, locator and your own text on every test picture, kept per picture; with a news bar and a scrolling LED ticker. New test card: a **circle card**.
- **CPU load** of the computer under the clock (QO-100 DATV).
- Tidier: no more "Spectrum: BATC (internet)" in the spectrum or "Outgoing: ..." over the transmit picture; the scroll bar of the settings panel no longer covers the panels' edge.

## 0.1.18

*2026-12-22*

- **DATV and QO-100 DATV are now two separate modes** in MODE, with the same look. **QO-100 DATV** works as before (QO-100 converter, BATC spectrum and chat, mosaic, channel keys, receive own signal; transmits only within 2403.250-2409.750 MHz) and keeps your current DATV settings. **DATV** is for every other band: it never uses the QO-100 converter, has its own settings (starting at 1255 MHz, 333 kS), shows the spectrum of the receiver itself under the picture (tap it to tune; the channel keys jump to the next signal) and transmits within your list of transmit bands.
- **DATV mosaic** (QO-100 DATV, receive): the switch **Picture | Mosaic** shows a tile for every station in the wideband spectrum. The receiver tunes to them in turn and keeps one picture of each; tap a tile to watch that station.
- **16APSK and 32APSK** for DVB-S2, receive and transmit (APSK is sent 1.4 dB lower to keep the amplifier linear). They need a strong signal: about 9-10 dB MER for 16APSK, 12-13 dB for 32APSK.
- **Fixed:** switching on "Receive own signal" while the Pluto modulates (F5OEO firmware) could make the Pluto drop off USB and freeze the program. The receiver now waits while the Pluto modulates ("Own signal: not while the Pluto modulates"), and a radio that is gone gets no more commands.

## 0.1.17

*2026-12-22*

- **DATV spectrum of the whole wideband transponder**: under the received picture the 9 MHz (10490.5-10499.5 MHz) in the look of BATC's wideband monitor: green bars, dB and MHz lines, the band plan channels as blue dashes, and above every signal its symbol rate and frequency. With internet the data come from BATC's monitor; without, the receiver sweeps the 9 MHz itself. **Tap a signal** to receive it with its symbol rate.
- **DATV side panel** works as on the transceiver screen: lips **Settings** and **Chat**, close with **>**, drag a lip for the width (remembered per view). The **TX** key is now in the top bar and the channel keys under the spectrum, so they are always in sight.
- **BATC chat** in the DATV screen (lip **Chat**): the last 100 messages of the QO-100 wideband chat, a count on the lip for new ones. Reading needs no name; to write, register with **/nick Callsign Name**.
- **DATV receive view**: drag the grip between picture and spectrum for a taller spectrum or a larger picture (double tap = normal).
- **Transmit bands**: the QO-100 uplink ranges are now rows of the list of transmit bands ("QO-100 SSB/CW" 2400.005-2400.490 MHz, "QO-100 DATV" 2403.250-2409.750 MHz) and apply only to those two modes; a row that is switched off stops transmitting in its mode.

## 0.1.16

*2026-12-21*

- **SDR firmware** (Settings > Update): shows the firmware of every connected radio and whether a newer one exists, and writes it only when you ask (never while transmitting). For the Pluto also the settings inside the Pluto itself, which can be kept through a firmware update.
- **DATV with F5OEO's Pluto firmware**: the DATV screen shows the Pluto's state (over MQTT), and with **Let the Pluto modulate** the Pluto makes the DVB-S2 signal itself; the program sends the transport stream over the network. After STOP the program puts the Pluto's sample rate back.
- **DATV camera**: a rotated camera fills the picture; no more test card at the start; **Zoom** (also out: whole picture, 0.75x) and **move the picture** with arrow keys. Arrows without room to move are grey.
- **DATV screen**: the side panel folds in with the handle on its left edge (transmit view: a larger picture) or gets wider when the handle is dragged; test pictures and a channel picker with the QO-100 band plan; a page about the test set-up.
- **QO-100 transmit limits**: SSB/CW transmits only on 2400.005-2400.490 MHz, DATV only with its centre on 2403.250-2409.750 MHz.
- **Band plan**: the segments of the QO-100 narrowband transponder (beacons, CW, digital modes, SSB, emergency frequency, ...) in the strip under the waterfall.
- **RTL-SDR**: choice of the kind of stick and direct sampling for HF.
- **Fan on a GPIO pin** (Raspberry Pi): on above a set temperature, off at power-off.
- **Fixed**: the transmit clock and the transmit timeout ran too fast while the Pluto modulated itself; the scroll bar of the DATV panel sits against the screen edge.

## 0.1.15

*2026-12-21*

- **Transmitting with CTCSS fixed**: the carrier dropped out about 30 times a second for a few milliseconds (Pluto, LimeSDR), so other radios did not recognise the CTCSS tone and kept their squelch closed. Transmit samples now go to the radio from their own thread; the signal is continuous (checked on a spectrum analyser).
- **Settings in a database**: settings, memory channels, band plan, DAB stations, QSO log and instrument presets are kept in one database. Older files are taken over once; nothing is lost.
- **Backups**: a backup of the database now or on a schedule (day and time, optionally at start-up when one is due), with or without recordings and pictures, to a USB stick, an external disk, a NAS or a folder; restore from the same place.
- **Side panel with tabs** on the radio screen, over the whole height of spectrum and waterfall, with the settings of the current mode under Setup; the buttons scroll when they do not fit.
- **Band plan editor**: colour per category with a new colour picker (none, basic colours, custom colour), favourite tick on the buttons; QO-100 buttons moved to MODE; the two CW modes are one now.
- **Repeater shift in the TX panel**, author on the welcome screen, LoRa presets with 3 decimals.
- **IQ recorder** with a stop button; several controllers can be connected (one of each kind per function).
- **New instruments**: EMI receiver (CISPR detectors, limit lines; when a limit line lies outside the scan, the scan moves to it), antenna analyser, Wi-Fi scanner (networks, channel use, time graph, SDR spectrum).
- **Settings**: Tasks shows network, disk and memory graphs; keyboard layout has its own tab; Bluetooth shows progress while scanning and connecting, and forgetting a device works again.
- **Many new decoders** (receive only, tested on synthetic signals; real signals may still show problems):
  - weak signal and digital voice: MSK144, Q65, FST4, FST4W, JT65, FreeDV, M17, FSQ, PI4, OPERA, NXDN, dPMR, P25 (identities);
  - pagers and data: FLEX, LoRa-APRS, RDS-TMC, ATIS, 5-tone selcall, ICAO SELCAL, MDC1200, ALE 2G, CCIR 493, FleetSync, UV-K5 messages, R09, SITOR-A, SITOR-B, EFR;
  - aviation and navigation: VDL Mode 2, HFDL, UAT 978, Inmarsat Aero, VOR, ILS localizer and glide path, marker beacons, DGPS, GBAS, GPS L1 position;
  - satellites: Meteor-M LRPT, Inmarsat-C EGC, ORBCOMM, FUNcube, COSPAS-SARSAT 406, Iridium (ring alerts, time, pager messages);
  - radiosondes: RS41 (with temperature and humidity), RS92, M10, M20, DFM, iMet, LMS6, MRZ, Horus Binary;
  - broadcast and time: DRM, DRM+, HamDRM, DCF77, MSF, TDF, WWV, RWM, BPM;
  - networks (cell information only, no calls, no identities): TETRA, TETRAPOL, GSM, DECT, LTE, LTE-M, NB-IoT, Sigfox, Bluetooth LE;
  - sensors: more ISM devices, tyre pressure, doorbells and alarm sensors.
- **Fixed**: the waterfall stood still at a span of 2 MHz with the receiver LO beside the frequency; the BAND panel on the Pi.

## 0.1.14

*2026-12-19*

- **New meter beside the frequency**: like a transceiver, with S/Po (S-meter on receive, power on transmit), ALC and COMP (speech compressor, how many dB it holds back). Squelch is a yellow line and triangle on the S/Po bar; drag it as before. The decoder view shows only the S/Po bar.
- **Volume tile with VU meters**: smaller icons, a VU behind the speaker and the microphone value. A muted microphone colours icon and value red; a headset that mutes itself only colours the icon red, struck out. The "MIC OFF" text is gone.
- **TX shift in MHz**: a shift of 1 MHz or more is shown in MHz.
- **Frequency digits**: all digits stand on one line again; a smaller font for frequencies of 10 digits or more.

## 0.1.13

*2026-12-19*

- **No more hum in FM**: the receiver no longer tunes exactly to your frequency but 100 kHz beside it; the program shifts the channel back. A repeater's CTCSS tone no longer turns into a humming buzz through the receiver's DC correction. You see no difference; Settings > Receive > "Receiver LO beside the frequency" (Off = as before).
- **Bluetooth headset**: after a restart the sound now returns to the Bluetooth headset by itself, also when it was still busy for a moment at the start.
- **Restart the program**: a new button in the power window (next to MENU) restarts only the program, in a few seconds.

## 0.1.12

*2026-12-18*

- **Memory channels** (soft key MEMORY): up to 1000 channels with name, mode, frequency, shift or split, CTCSS/DTCS and filter, in **groups** like an Icom radio. Tap a channel to use it, hold it to edit, move or delete it. A new installation brings lists of Belgian repeaters (2 m, 70 cm, 23 cm, D-STAR); channels you already have are never changed.
- **Backups**: export and import all memory groups as a CSV file, also Icom CSV files (as a new group, added to a group, or replacing a group).
- **Header chips**: the tuning step, the memory channel and the voice memory are chips: tap = list, mouse wheel = next/previous. A single tap on the voice memory sends it, a double tap opens the voice memory window.
- **Filters**: three filters per mode with a bandwidth you choose (SSB 1.5-3.5 kHz, CW 100 Hz-1.2 kHz, AM 3-15 kHz, FM 5.5-25 kHz), for receive and transmit. The chip shows the bandwidth ("2.4K"), the spectrum shows the filter shape.
- **FM**: DTMF keypad and 1750 Hz tone, DTCS codes; the FM deviation follows the filter.
- **Header**: shorter chips (SQL, GAIN), the S-meter on the right.
- **FM receive**: the CTCSS tone is filtered out of the audio much better (steeper 300 Hz high-pass plus a notch on the tone): no hum any more.
- **Fixed**: after a restart the sound did not return to a Bluetooth headset that connects a few seconds later.

## 0.1.11

*2026-12-18*

- **Voice**: microphone EQ (presence boost), ALC against SSB splatter, a roger beep, and **VOX** (in the Volume window, off after every start). Settings > Transmit, section Voice.
- **Voice memories** (soft key VOICE in FM, AM, USB, LSB): 8 messages of up to 60 s with names; record, listen on the speaker, send once or repeated, import a WAV file from a USB stick.
- **Volume**: the tile shows speaker and microphone on two lines; mouse wheel over a line changes it, double tap mutes it (red). The Volume window has mute keys, LED level meters for speaker and microphone, VOX with its threshold, and **Devices** for the sound card. The microphone level now runs 0-100 % with the gain in dB; your setting is kept.
- **Network control**: a Hamlib rigctld port for WSJT-X, fldigi, Gpredict and logbooks (Settings > Controls; PTT over the network only when you allow it).
- **QO-100 beacons**: decoders for the text of the middle PSK beacon and the DX spots of the multimedia beacon (decoder group Satellite).
- **QO-100 DATV**: channel 14 (10499.25 MHz) added.
- **Safer start**: the Pluto's transmitter is made quiet when the program opens it, also after a crash.
- **Fixed**: after QO-100, choosing MeshCore or another decoder showed 10 GHz frequencies and ignored a typed frequency.

## 0.1.10

*2026-12-18*

- **Crystal correction** (Settings > Station): one correction for receiving and transmitting, because the radio uses one crystal for both. Your value is kept.
- **Calibration**: choose where the correction comes from: internet time (NTP), the network clock (PTP, Raspberry Pi), a DAB transmitter, manual, or an external reference (then no correction at all). Every measurement asks before its value is applied; NTP needs at least 10 minutes; every measurement has a time limit and stops when you leave the Station tab.
- **QO-100**: transmitting uses the crystal correction only; receiving uses the beacon calibration, which now stays right when the crystal correction changes.
- **GPS**: choose the port and the speed (also 38400 and 115200 Bd, e.g. Holux M-215), or search all ports with Scan. 4800 Bd now works on the Raspberry Pi.
- **Position**: from the GPS or typed by hand (locator, latitude, longitude, with conversion both ways). The GPS position is updated at an interval you choose; without GPS data for a while the manual position is used again.

## 0.1.9

*2026-12-17*

- **DAB+ radio** (MENU > DAB+ radio): listen to digital broadcast radio, with a scan of all channels, a station list, the running text and the pictures of the station. The stations found, the last station and its settings are remembered. The radio must reach 174 - 240 MHz.
- **Band plan**: Digital radio DAB+ goes to the channel you listened to last and shows 2 MHz, so that you see the signal; the channels are in the strip.
- **Span of the spectrum**: the SPECTRUM key, its list and the text at the top right of the spectrum now show the same value. New choices: 2 MHz, 1 MHz, 500, 250, 200, 100, 50, 25, 20, 10, 5 and 2 kHz.

## 0.1.8

*2026-12-17*

- **ADALM-Pluto without sound and transmitting**: with some Plutos nothing was heard, no decoder worked and the message "Transmitting is not possible at this sample rate" appeared. They report a sample rate that is 1 Hz lower; that is now accepted.
- **Demo instead of your radio**: when the radio was not ready yet at power-on, the program stayed on the demo signals, where nothing is really transmitted. It now switches to the radio as soon as that is ready, and says so when you transmit on the demo.
- **Headset**: a USB headset is now used by itself, also another one than the last time and one that is plugged in later. Before, the sound could go to the headphone socket of the Raspberry Pi and the microphone stayed off. Your own choice still goes first.
- **Microphone**: a microphone that is switched off or nearly at zero in the sound card itself is switched on.
- **Mute button**: "microphone off" on the headset (with some headsets also raising the microphone arm) no longer switches the sound off.
- **Transmitting**: a message when TX POWER is 0 % (nothing goes out then) or when there is no microphone.
- **Frequency out of range**: a message when the radio cannot tune to a frequency, and it never transmits on another frequency instead. A standard ADALM-Pluto works from 325 to 3800 MHz: no 2 m or 4 m.
- **Crash**: closing a window, for example with BAND > Custom frequency, could stop the program.
- **Power button** (Raspberry Pi): a red button in MENU to restart the Raspberry Pi or to switch it off safely.
- **QO-100 in BAND**: one tap to QO-100 SSB / CW or QO-100 DATV, and one tap back to any other band. The transverter settings switch along by themselves.
- **Bands**: after choosing a band, tuning and transmitting stay inside that band; **Custom frequency** makes everything free again. Bands that your radio cannot receive are grey.
- **DATV with H.265 on a Raspberry Pi 4**: the picture is now made fast enough.
- **QO-100 transmit frequency**: a repeater shift that was still set no longer counts on QO-100.
- **LNB for QO-100**: choose your kind of LNB in Settings > Transverter, also one with two outputs and its own LO for DATV (Octagon Twin). The program shows what arrives at the radio and takes the right LO by itself, also from the band plan.
- **Band plan**: an arrow in front of the title goes back to the previous window.

## 0.1.7

*2026-12-17*

- **Band plan**: a coloured strip under the waterfall shows what the frequencies are used for, from 150 kHz to 6 GHz: amateur bands with their parts, broadcast, aviation, maritime, CB and PMR446, mobile phone, satellites and more. Tap the strip for a list; a tap on a line tunes to it and sets the mode. Also in BAND > Band plan.
- **Your own band plan**: the plan is a text file (bandplan.txt) that you can change; an update never overwrites your changes. Settings > Receive switches the strip on or off and reads the file again.
- **Service log**: also contains the band plan.
- **Radio pulled out**: after plugging it in again the radio (ADALM-Pluto, LimeSDR, HackRF, RTL-SDR) starts again by itself, with the same frequency, gain and mode. Transmitting stays off until you start it.

## 0.1.6

*2026-12-17*

- **Service log**: the program keeps a log to find the cause of problems, with extra attention for sound and microphone. Settings tab Update exports it as one file, together with your settings (without passwords and keys): to a USB stick on the Raspberry Pi, to a folder on the PC.
- **Release notes**: those of the installed version can be read at any time, also without a newer version (settings tab Update).
- **PC**: after a double click the program now also comes back when it restarts by itself, for example after changing the language.
- **About**: also shows the computer (system, memory, free memory, storage, temperature) and the connected devices.
- **Test**: a new settings tab checks what is connected: radio, speed of its connection, sound, microphone, touch screen, knobs, GPS, internet, Bluetooth, camera, USB stick, storage and power supply. It says what to do when something does not work. Nothing is transmitted.
- **Camera** (Raspberry Pi): internal video channels no longer appear in the DATV camera list as USB cameras.
- **Volume**: a second slider sets the own volume of the headset or sound card, which is often at half. It is remembered.

## 0.1.5

*2026-12-17*

- **Decoder view**: the bar above the spectrum (CENTER / FIX, HOLD, speed, reference level, averaging, peak hold, look) is now there too, with shorter names.
- **Spectrum**: tap the text at the top right (such as 200 kHz / 10 dB) for the next span: narrower each time, after 16 kHz the full width again.
- **Transmit power**: remembered, also after a restart, separately for the radio, the decoders, DATV and each instrument, and for each kind of radio. Nothing transmits by itself.
- **Mouse wheel**: with the pointer on VOLUME, TX POWER, SQL or PRE-GAIN the wheel changes that value.
- **Spectrum / waterfall**: drag the border between them up or down; double tap = the normal place.
- **Clock**: the date and the texts beside the time no longer move with every second.
- **Settings**: a copy is made before every update, and settings of an earlier version in another place are taken over. Settings tab Update has a button for the factory settings; you can put your own settings back afterwards.

## 0.1.4

*2026-12-17*

- **Update tab**: shows which radio is in use and its firmware version (ADALM-Pluto, LimeSDR, HackRF One; an RTL-SDR has none).
- **Keyboard**: the arrow keys move through all menus and screens, **Enter** chooses, **Esc** closes a menu.
- **Mouse**: the wheel scrolls the list under the pointer (now also in the Windows version); scroll bars are wider and can be dragged.
- **Settings**: the tab bar always follows the open tab; arrows at its ends show that there are more tabs.
- **Menus**: the keys fill the whole width in straight columns.
- **CTCSS**: the tones for receive and transmit moved from the settings to the squelch window (tap **SQL** in mode FM). With a receive tone the tone alone opens the squelch; the level counts again when it is off.
- **PRE-GAIN** (was GAIN): now a label at the top. Tap = slider, double tap = 0 dB, red = 0 dB. Its old key is empty for now.
- **Broadcast FM (WFM)**: RDS (station name, kind of programme, radio text) at the bottom of the waterfall, and stereo sound; the STEREO / MONO label switches.
- **Headset**: hold **Volume +** or **Volume -** and the volume keeps changing.
- **Spectrum and waterfall**: new look (line, white or coloured), a frequency scale, peak hold, hold, speed, reference level, averaging and CENTER / FIX in a bar above it. Zooming in now really measures finer, down to 16 kHz wide.
- **Red line**: returns to the middle of the screen when you let go or stop turning; spectrum and waterfall move along. Signals in the waterfall no longer jump sideways a little when you tune.
- **Windows version**: no longer stops when Windows switches to another sound device.

## 0.1.3

*2026-12-16*

- **USB keyboard and mouse**: they now also work when plugged in while the program runs. The keyboard types letters, digits and accents in the layout of the Raspberry Pi (AZERTY, QWERTY ...).
- **Mouse**: a normal arrow as pointer; the wheel scrolls lists and tunes.
- **Keypad**: on an AZERTY keyboard the digit row works without Shift.
- **Privacy**: keys of a keyboard are no longer written to the system log.
- **Band**: **Custom frequency...** in the list lets you type any frequency.

## 0.1.2

*2026-12-16*

- **Raspberry Pi OS Trixie**: the program now runs on the current Raspberry Pi OS Lite (64-bit). There are no new versions for Bookworm (Legacy) any more.
- **Help**: the installation page is about Trixie.
- **Updates**: an older version can never be installed over a newer one.

## 0.1.1

*2026-12-16*

A small version, also to try out updating.
- **Welcome screen**: shows the callsign of the maker, ON4BDH; your own callsign is shown large once it is filled in.
- **Help**: clearer instructions for installing on a Raspberry Pi.
- **Updates**: choose how often the program looks for a new version: never, 1 hour, 1 day, 7 days or 1 month.

## 0.1.0

*2026-12-16*

First release for the Raspberry Pi.
- Receiver and transmitter for the ADALM-Pluto, LimeSDR, HackRF One and RTL-SDR.
- **Digital modes**: CW, FT8, FT4, WSPR, JS8, PSK, RTTY, SSTV, APRS, MeshCore, Meshtastic and more.
- **DATV** for QO-100, also with a camera; the camera picture can be rotated.
- **Measuring instruments**: spectrum analyser, generator, network analyser, power meter, tester.
- **World clock** with day and night: tap a clock.
- **Updates** from inside the program: Settings, tab Update.
