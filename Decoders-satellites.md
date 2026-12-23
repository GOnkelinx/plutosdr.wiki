Part of the [digital modes overview](Digital-modes). List group **Satellite**.

## FUNcube telemetry (AO-73)

FUNcube-1 (AO-73) and the other satellites with the FUNcube telemetry format send a block of telemetry
every 5 seconds on 145.935 MHz: BPSK at 1200 bits a second, protected with the AO-40 error correction
(convolutional code, interleaving, Reed-Solomon).

- **Antenna**: a 2 m antenna outdoors; a vertical or a small Yagi pointed at the satellite. Pass times:
  a satellite tracking site or app.
- **Tuning**: choose **FUNcube telemetry (AO-73)** and put the red line on 145.935 MHz (PRESET). The
  Doppler shift (up to about 3.5 kHz) and the radio's own offset are followed by the decoder (up to about
  5 kHz).
- **Output**: a line per block: time, satellite, frame type, sequence number, battery voltage and
  temperature, solar panel voltages and current, system current, panel temperatures, transmitter power,
  "eclipse" when the satellite is in the earth's shadow and "safe mode"; "(n bytes corrected)" when
  Reed-Solomon repaired errors. Frames with a "fitter message" (text that the satellite team uploads) also
  show that text.
- **Status line**: carrier lock, frames received and not decodable, the last frame, frequency offset.
- Needs a signal of about 6 dB above the noise in 1200 Hz.

## ORBCOMM

The ORBCOMM satellites (machine-to-machine messaging, about 750 km up) send continuously on 137-138 MHz:
SDPSK at 4800 bits a second, about 10 kHz wide. The decoder shows which satellites are heard, where
they are (the satellite sends its own position) and the channels they use.

- **Antenna**: a 137 MHz antenna for satellites (turnstile, QFH or V-dipole) or a vertical outdoors.
- **Tuning**: choose **ORBCOMM satellites** and put the red line on one of the downlink frequencies
  (PRESET, 137.25-137.80 MHz). A satellite is above the horizon several times an hour. The decoder follows
  the Doppler shift and the radio's offset up to about 5 kHz.
- **Output**: a line when a new satellite is heard (number and frequency), its position, height and speed
  every 30 s with the satellite's own clock, and once the list of downlink channels it announces.
- **Table**: every satellite heard with its downlink, position, height, satellite time and when it was
  last heard.
- **Status line**: in sync or searching, packets good / bad, frequency offset, satellites, messages.
- The messages of the users themselves are not shown (they are short binary packets of the network).

## GPS L1 position

The GPS satellites send on 1575.42 MHz (L1) a spread-spectrum signal (the C/A code, 1.023 Mchip/s, about
2 MHz wide) that lies well below the noise. The decoder finds the satellites, follows them, reads their
orbit data from the 50 bit/s navigation message and computes the position of the antenna, like a GPS
receiver.

- **Antenna**: a GPS antenna with its own amplifier (active antenna, 3-5 V) outdoors or behind a window
  with a view of the sky. It needs power through the coax (a bias tee, or a radio that supplies it); a
  passive antenna on a long cable hears too little.
- **Tuning**: choose **GPS L1 position (C/A)**; the red line goes to 1575.420 MHz. The decoder searches
  +-10 kHz around it (+-40 kHz when it finds nothing in a whole round), so a radio up to about 25 ppm off
  works.
- **How long**: satellites are found within a few seconds when the signal is strong enough (above about
  35 dB-Hz); a satellite's orbit data takes 18-30 s after it is found (the subframes 1-3 of its message).
  The first position comes once 4 satellites have their orbit data, usually within a minute.
- **Output**: a line for every satellite found (PRN, Doppler) or lost, when its orbit data is complete,
  and every 10 s the position (latitude, longitude, height above the WGS-84 ellipsoid), the number of
  satellites and the GDOP, with the time in UTC.
- **Table**: one row per channel (up to 8): PRN, state (pull-in, tracking, bit sync, navigation data),
  C/N0, Doppler, elevation and azimuth (after the first position), the time of week from the satellite
  and whether its orbit data is complete.
- **Status line**: the PRN being searched or the fix (satellites, GDOP, number of fixes) and the
  frequency error of the radio's crystal in ppm, measured from the Doppler of the satellites.
- The position is not used by the rest of the program (station position, locator); that comes from a
  GPS receiver on a serial port (Settings > Station).
- Needs a fair amount of CPU: on a Raspberry Pi about half of one core. When the computer cannot keep up,
  pieces of the signal are skipped (status line) and the satellites need longer for their orbit data.

## Iridium
Receives the downlink of the Iridium satellites (L band, 1616-1626.5 MHz). Tune to **1626.2708 MHz**, the ring
alert channel: the whole simplex band (ring alerts, pager channels) and the top of the duplex band are then in
view. You need an L-band antenna with a clear view of the sky (a GPS-style patch or a small helix) and
preferably an LNA. Every burst is found and demodulated (DQPSK, 25 ksym/s) and recognised by its frame type:
- **IRA ring alerts**: satellite number, beam, position and height of the satellite, Doppler shift.
- **IBC broadcast**: satellite and beam, the **Iridium time** (converted to UTC, with the difference to this
  clock), TMSI expiry time, maximum uplink power and channel assignments (time slot, sub-bands).
- **ITL time/location** frames: version, orbital plane, the satellite's place in its plane, message type and the three
  raw data values. An ITL sent together with a ring alert tells the plane and place of that satellite; the table then
  shows it as "42 (P3/5)". The time inside ITL is not publicly documented; the Iridium time comes from IBC.
- **IMS pager messages** (the Iridium paging service, like POCSAG): the text or numeric message with its
  number, parts joined into one message, checksums checked.
- Traffic frames (IDA, IIP, ISY, IU3, voice) are only counted (a summary line every 5 minutes).
The table lists the satellites and beams heard with the satellite's Iridium time. Never shown: subscriber
identities (TMSIs, pager addresses), voice and data contents.

## QO-100 beacons

Two decoders read the digital beacons of the geostationary amateur satellite QO-100 (Es'hail-2,
26 degrees east). Both need the QO-100 receive set-up: an LNB on a dish and the QO-100 transverter
profile (see [Transverter](Settings-Transverter)); the beacons are in the narrowband transponder
at 10489.5-10490 MHz. Choosing one sets **USB** and tunes to the beacon (**PRESET**). The decoders
work on the audio, find the signal themselves within the passband and never transmit.

- **QO-100 PSK beacon (text)** (id QO100-P3): the middle beacon on 10489.750 MHz, AMSAT's 400 bit/s
  PSK text beacon in the AO-40 format. Dial 10489.7485 MHz, so the signal sits at about 1.5 kHz audio.
  Every block of 8 lines of 64 characters is shown with a header line "[12:34:56 UTC] P3 block K  CRC
  ok": the block letter and how it was checked (**CRC ok**; **FEC** = repaired by the AO-40 error
  correction that follows every frame; **FEC, lines 5-8 unchecked**; **CRC error** = shown as received).
  Status line: "searching for the beacon", "carrier 1500 Hz, waiting for a frame", then the number of
  frames, how many had a good CRC and how many were repaired.
- **QO-100 multimedia beacon (DX spots)** (id QO100-MM): AMSAT-DL's HSmodem beacon on 10489.995 MHz,
  2400 Bd 8APSK, about 3 kHz wide. Dial 10489.993 MHz with the wide SSB filter (100-4100 Hz), set by the
  decoder. Of everything the beacon sends, the DX cluster spots ("DX  ...") and the reports of the CW
  skimmers ("CW  ... de skimmer") are shown, one line each with the UTC time; the same spot is shown only
  once. Pictures, files, bulletins and the waterfall spectra of the beacon are not shown. Status line:
  "searching for the beacon", "carrier found, Es/N0 12 dB, waiting for a frame" or "locked, Es/N0 12 dB,
  n frames".

Both beacons are strong with a 60-80 cm dish; if nothing comes in, check the LNB correction first
(the beacon must be at its place in the waterfall).

## Limits

- FUNcube: the whole-orbit data and the high-resolution data in the block are not shown, only the real
  time telemetry.
- ORBCOMM: no message contents; uplink and gateway channels are shown only as frequencies.
- GPS: only L1 C/A (no L2/L5, Galileo, GLONASS or BeiDou); no SBAS corrections, no ionosphere or
  troposphere model (a few metres more error); the almanac is not used.
- Iridium: ring alerts, broadcast (IBC), time/location (ITL) and pager (IMS) frames are decoded; traffic
  frames are only counted; voice, data and the uplink are not decoded. Not yet tried on real recordings.
- QO-100: only the text of the PSK beacon and the DX spots / CW skimmer reports of the multimedia beacon.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
