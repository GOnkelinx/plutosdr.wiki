Part of the [digital modes overview](Digital-modes). List group **Weak signal**.

These modes send in fixed UTC time slots and are decoded at the end of each slot, all
signals in the passband at once. They work far below the noise you can hear.

## Common to all

- **Mode**: choosing one of them sets **USB**. The audio passband is about 250-2750 Hz.
- **Tuning**: put the red line on the dial frequency of the band (**PRESET** lists them)
  and do not move it: the stations are spread over the audio range, there is nothing to
  tune per station.
- **Clock**: the computer clock must be right to well under a second (UTC). On the
  Raspberry Pi the clock is set over the network (MENU > Settings > Network, NTP). A decoder
  started in the middle of a slot waits for the next one ("waiting for the start of a
  slot").
- **Noise blanker / noise reduction / notch** are off while a decoder runs.
- Decoding runs in the background at the end of each slot; the lines appear a moment after
  the slot ends.

## FT8

FT8 (WSJT-X, K1JT and others): 15 s slots, 8-FSK, 50 Hz wide, about -21 dB SNR in 2.5 kHz.
The decoder is kgoba's ft8_lib.

- **Frequencies (dial, USB)**: 1.840, 3.573, 7.074, 10.136, 14.074, 18.100, 21.074, 24.915,
  28.074, 50.313 and 144.174 MHz.
- **Search range**: 200-3000 Hz audio (in practice the USB passband).
- **View**: instead of the plain text a list of decoded messages: UTC time, SNR in dB,
  time offset in s, audio frequency in Hz and the message. Green = a CQ call, red = a
  message to you. Tap a station to answer it; see [FT8 and FT4](Transmit-apps#ft8-and-ft4) for the
  buttons (CQ, TX on/off, Stop). The audio spectrum is hidden.
- **Status line**: the slot being received, "decoding..." at the end of it, then the number
  of decodes of the last slot (and how many slots were skipped when decoding could not keep
  up). The same for FT4 and WSPR.
- Callsigns in brackets &lt;...> are hashed calls; the name is filled in when the full call
  was decoded before.

## FT4

FT4: 7.5 s slots, 4-FSK, 90 Hz wide, for contests; a few dB less sensitive than FT8. Same
decoder, same list and same transmit app as FT8.

- **Frequencies (dial, USB)**: 3.575, 7.0475, 10.140, 14.080, 18.104, 21.140, 24.919, 28.180
  and 50.318 MHz.

## WSPR

WSPR-2 (Weak Signal Propagation Reporter): beacons send callsign, locator and power in
2-minute slots starting on even UTC minutes; a transmission lasts 110.6 s and is 6 Hz wide.
The decoder is the WSPR decoder of x6100_gui.

- **Frequencies (dial, USB)**: 1.8366, 3.5686, 7.0386, 10.1387, 14.0956, 18.1046, 21.0946,
  24.9246, 28.1246 and 50.293 MHz.
- **Search range**: 1390-1610 Hz audio (the WSPR band is 200 Hz wide around 1500 Hz); at
  most 20 decodes per slot.
- **Output**: one line per spot: UTC time, SNR in dB, time offset, audio frequency in Hz,
  callsign, locator and power in dBm.
- **Beacon**: a **Beacon on / off** button above the text sends your own WSPR beacon, see
  [WSPR beacon](Transmit-apps#wspr-beacon).

## JS8

JS8 (JS8Call): FT8-style modulation with free text, heartbeats and relays; a message longer
than one frame is sent in several slots. The decoder is js8core (GPL-3.0). There is one list
entry per speed:

- **JS8** (Normal): 15 s slots.
- **JS8 Fast**: 10 s slots.
- **JS8 Turbo**: 6 s slots.
- **JS8 Slow**: 30 s slots, the most sensitive.

Details:

- **Frequencies (dial, USB)**: 1.842, 3.578, 7.078, 10.130, 14.078, 18.104, 21.078, 24.922,
  28.078, 50.318 and 144.178 MHz (JS8Call's default list).
- **Output**: one line per frame: UTC time, SNR in dB, audio frequency in Hz and the text.
  A low-confidence decode is shown in [brackets], as in JS8Call. A message of several frames
  is shown again as a whole on a line starting with ">>".
- **Status line**: the speed and what the decoder is doing ("waiting for a slot", "busy,
  slot ..." or the result of the last slot).
- Receive only: the program does not send JS8.

## FST4

FST4 (WSJT-X): 4-GFSK with LDPC(240,101), for LF/MF and weak HF paths. One list entry per
T/R period: **FST4-15**, **FST4-30**, **FST4-60**, **FST4-120** and **FST4-300** (s). The
longer the period, the narrower and more sensitive: about -21 dB (15 s) to -35 dB (300 s)
in 2.5 kHz. Our own receiver after WSJT-X (coherent symbols, belief propagation, then
ordered-statistics decoding).

- **Frequencies (dial, USB)**: 0.136, 0.4742 and 1.839 MHz.
- **Search range**: 200-3000 Hz audio.
- **Output**: UTC time, SNR in dB, time offset in s, audio frequency of the lowest tone in
  Hz and the message (standard 77-bit messages, as FT8).
- FST4W: see below.

## FST4W

The beacon variant of FST4, like WSPR but for LF/MF: the same 4-GFSK frame with LDPC(240,74) over a
50-bit WSPR message. List entries **FST4W-120** and **FST4W-300** (s); usual dial frequencies 136.0 kHz,
474.2 kHz and 1836.6 kHz in USB, signals around 1400 - 1600 Hz audio.

- **Output**: time, SNR (dB in 2500 Hz), dt, audio frequency, then call, locator and power in dBm
  ("ON4BDH JO20 37").
- Messages with a compound call or a 6-character locator (WSPR types 2 and 3) show as
  `&lt;type 2 message>` / `&lt;type 3 message>`.
- The periods of 900 and 1800 s are not offered: one period would need 130 - 260 MB of memory.

## Q65

Q65 (WSJT-X): 65-FSK with a Q-ary code, for EME, ionospheric and tropospheric scatter and
other paths with Doppler spread. List entries **Q65-15A**, **Q65-30A**, **Q65-30B**,
**Q65-60A** ... **Q65-60D**: the number is the T/R period in s, the letter the tone spacing
(A = 1x, B = 2x, C = 4x, D = 8x the symbol rate; wider for more Doppler spread). The decoder
uses WSJT-X's own Q65 code library (third_party/wsjtx_q65), with our own synchronisation.

- **Frequencies (dial, USB)**: 50.275, 144.116, 432.065, 1296.065 and 10368.2 MHz.
- **Search range**: 200-3000 Hz audio; about -24 dB (30A) to -27 dB (60A) in 2.5 kHz.
- **Output**: as FST4; the audio frequency is that of the sync tone.
- No averaging over several periods and no "a priori" decoding with known calls.

## JT65

JT65 (K1JT): 65-FSK with Reed-Solomon (63,12), one-minute periods (on even and odd minutes),
mainly for EME. **JT65A** (HF and 6 m), **JT65B** (2 m, 70 cm) and **JT65C** (23 cm and up)
differ in tone spacing. The Reed-Solomon soft decoder is our port of WSJT-X's ftrsd2 (Karn's
RS code in third_party/wsjtx_rs). Sensitivity about -24 dB in 2.5 kHz.

- **Frequencies (dial, USB)**: JT65A 1.838, 3.576, 7.076, 10.138, 14.076, 18.102, 21.076,
  24.917, 28.076 and 50.276 MHz; JT65B 144.120 and 432.065 MHz; JT65C 1296.065 and 2304.065 MHz.
- **Output**: as FST4; the audio frequency is that of the sync tone.
- **Messages**: the old 72-bit format: standard messages (CQ, calls, locator, report, RRR,
  73), CQ with a number or two letters, and free text of 13 characters. Compound calls
  with a prefix or suffix (PA/ON4BDH) are not decoded; no deep search or averaging.

## MSK144

MSK144 (WSJT-X): meteor scatter on 6 m and 2 m. The station sends the same 72 ms frame
(LDPC(128,90) with CRC13, standard 77-bit messages) over and over for the whole 15 s period;
you hear it only during the short reflections on meteor trails (pings). The decoder looks
for pings, averages up to three frames and decodes them.

- **Frequencies (dial, USB)**: 50.260, 50.280, 144.150 and 144.360 MHz.
- **Search range**: 1500 Hz +- 100 Hz audio (the signal is 2.4 kHz wide around 1500 Hz).
- **Output**: UTC time of the period, SNR in dB of the ping, the time of the ping in the
  period in s, audio frequency and the message. A ping of a quarter second at 0 dB (in
  2.5 kHz) decodes; a long one down to about -2 dB.
- Short messages (Sh) and 30 s periods are not supported.

## PI4

PI4 is the digital part of the "next generation" VHF/UHF/SHF beacons: every UTC minute the beacon
sends its callsign in PI4 (4 tones, seconds 0 - 24), then its callsign in CW and a plain carrier
until second 59.5. Tune in USB a little below the beacon so the carrier is between 300 and 3000 Hz.
The decoder searches each minute at second 26 and shows callsign, carrier audio frequency, SNR and
DT (time offset). The computer clock must be right within about one second (NTP or GPS).

## OPERA

OPERA beacons key a carrier on and off very slowly: one callsign takes 30 s (Op05) up to 32 min
(Op32). The decoder listens to all speeds at once between 400 and 2400 Hz audio, at any time
(there are no time slots), and shows the callsign with mode, frequency and SNR when a whole
transmission was received. Callsigns have at most 6 characters with the digit at position 2 or 3.

## Settings

In the side panel, page **Settings** (JS8):

- **JS8 time correction**: -2000 to +2000 ms, default 0. The slots are taken this much later
  than the clock says (like JS8Call's time drift); use it when the clock or the audio path
  is late and cannot be corrected. JS8 tolerates about +-1 s. FT8, FT4 and WSPR have no
  correction: their clock must be right.

Only in the settings database (pluto_radio.db in the settings folder, table decoder_param or setting; no control in the program):
**js8_low_hz** and **js8_high_hz**, the audio range JS8 searches (default 200 and 3000 Hz).

Own callsign and locator: MENU > Settings > Station. Sending FT8/FT4 and the WSPR beacon: the side panel
of those decoders, page **Settings**, see [Transmit apps](Transmit-apps#options-side-panel-page-settings).

## Limits

- FT8, FT4, WSPR, FST4, Q65, JT65, MSK144 (ft8_lib, x6100 WSPR, WSJT-X code) and JS8 (js8core, needs fftw3f and C++20) are not
  in the Windows build made with Visual Studio; the MSYS2 and Raspberry Pi builds have them
  (JS8 only when fftw3f was found).
- Receive only for JS8, FST4, Q65, JT65 and MSK144; FT8, FT4 and WSPR can also send through the transmit apps.
- PI4: only the callsign of the PI4 part (not the CW part); OPERA: callsigns of at most 6 characters, no
  locator or power. Both receive only.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
