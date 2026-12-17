Part of the [digital modes overview](Digital-modes). List group **Weak signal**.

These modes send in fixed UTC time slots and are decoded at the end of each slot, all
signals in the passband at once. They work far below the noise you can hear.

## Common to all

- **Mode**: choosing one of them sets **USB**. The audio passband is about 250-2750 Hz.
- **Tuning**: put the red line on the dial frequency of the band (**FREQUENCY** lists them)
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

## Settings

MENU > Settings > Digital:

- **JS8 time correction**: -2000 to +2000 ms, default 0. The slots are taken this much later
  than the clock says (like JS8Call's time drift); use it when the clock or the audio path
  is late and cannot be corrected. JS8 tolerates about +-1 s. FT8, FT4 and WSPR have no
  correction: their clock must be right.

Only in the settings file (settings.ini in the settings folder, no control in the program):
**js8_low_hz** and **js8_high_hz**, the audio range JS8 searches (default 200 and 3000 Hz).

Own callsign and locator: MENU > Settings > Station. Sending FT8/FT4 and the WSPR beacon:
MENU > Settings > Apps, see [Settings: Apps](Settings-Apps#ft8--ft4).

## Limits

- FT8, FT4 and WSPR (ft8_lib, x6100 WSPR) and JS8 (js8core, needs fftw3f and C++20) are not
  in the Windows build made with Visual Studio; the MSYS2 and Raspberry Pi builds have them
  (JS8 only when fftw3f was found).
- Receive only for JS8; FT8, FT4 and WSPR can also send through the transmit apps.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
