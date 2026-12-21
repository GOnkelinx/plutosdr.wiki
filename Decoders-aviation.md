Part of the [digital modes overview](Digital-modes). List group **Aviation**.

## ADS-B aircraft

Airliners and many smaller aircraft send their identity, position, altitude and speed about twice a
second on **1090 MHz** (ADS-B, Mode S extended squitter). Own implementation, in every build. Receive
only.

- **Tuning**: put the red line on **1090 MHz** (offered in the decoder's frequency list). It reads the IQ signal itself
  (2 MHz wide), not the audio: mode, filter and squelch do not matter. Use the highest gain that does
  not overload; an antenna for 1090 MHz (a quarter-wave whip of 6.9 cm, or a collinear) helps a lot.
- **Table** above the text: the aircraft heard in the last 5 minutes (at most 80 on show): ICAO address
  (6 hex digits, fixed per aircraft), callsign (flight number), barometric altitude in feet, ground
  speed in knots / track in degrees, distance in km, position, time last heard. With the station's
  position known (Settings, Station) the nearest are on top, otherwise the last heard.
- **One line** when an aircraft is first heard, when its callsign arrives and at its first position:
  time (UTC), ICAO address, callsign (or "new aircraft"), altitude, position, distance.
- **Position**: an aircraft sends its position in two alternating halves (even/odd); the first
  position needs one of each within 10 seconds, after that each message alone. Positions more than
  600 km from the station are ignored (wrong decoding).
- **Status line**: "no aircraft", or the number of aircraft and of messages received.
- **Range**: typically 100-250 km with an outdoor antenna (aircraft fly high); a few tens of km
  indoors. Only messages with a correct checksum are used (one wrong bit is repaired).

## ACARS

ACARS is the text datalink between aircraft and their airline: positions, flight plans, weather,
engine data, free text. 2400 bit/s on VHF **AM**. Own implementation, in every build. Receive only.

- **Mode**: **AM** is set when the decoder is chosen; the decoder reads the audio, so the AM filter
  must be at least 5 kHz wide. Leave the squelch open or low.
- **Frequencies**: Europe 131.525, 131.725, 131.825 and 136.900 MHz; North America 131.550 and
  130.025 MHz. Put the red line on the channel. Messages come in bursts of under a second; the
  aircraft's own transmissions are heard much further than the ground stations.
- **One block per message**: time (UTC), registration (e.g. PH-BXA), flight number (from the
  aircraft only), label (2 characters: the kind of message), message number, "+" when more blocks
  follow, a few labels explained, then the text below, indented. "(n characters repaired)": the
  checksum repaired characters with a parity error.
- **Table** above the text: the aircraft heard (last heard on top): registration, flight, last label,
  number of messages, time last heard.
- **Status line**: "no messages", "receiving a message", or the number of messages and aircraft.
- Messages may contain airline business; in many countries listening is allowed, passing them on is
  not.

## VDL Mode 2

VDL Mode 2 is the digital successor of ACARS on VHF: 31.5 kbit/s (D8PSK, 10 500 symbols per second)
in 25 kHz channels. It carries ACARS messages and the ATN / CPDLC datalink between pilots and air
traffic control. Own implementation, in every build. Receive only.

- **Tuning**: choose **VDL2** and take a channel from the frequency list: **136.975 MHz** is the common
  signalling channel used everywhere in Europe; 136.875, 136.775, 136.725 and 136.825 MHz carry traffic
  in some areas. The decoder reads the IQ signal itself (one channel around the red line, offsets up to
  about 3 kHz are fine): mode, filter and squelch do not matter.
- **One line per frame**: time (UTC), sender and receiver address (24 bits, 6 hex digits; for an
  aircraft this is its ICAO address, the same as in ADS-B) with their kind (aircraft, ground station,
  all), the frame type (I = data, U XID = link set-up, ...) and "airborne" / "on ground" for aircraft.
  ACARS inside the frame is shown like the ACARS decoder does: registration, flight, label, message
  number and the text below. Other data frames: "X.25 / ATN data" with their length (not decoded
  further). "(n corrected)": header bits and Reed-Solomon symbols that were repaired.
- Acknowledgement frames are only counted; the identification frames (XID) of a ground station are
  shown once a minute per station.
- **Table**: every station heard: address, kind, registration and flight (from ACARS), time last heard,
  number of frames, signal level.
- **Status line**: bursts received and frames decoded, bursts without a good frame.
- A burst needs about 13 dB signal-to-noise in the 25 kHz channel: the aircraft are usually strong,
  the ground stations are heard within line of sight.

## HFDL

HF Data Link (ARINC 635) carries ACARS and position reports between aircraft over the oceans and about
15 ground stations worldwide (Shannon in Ireland is the nearest to Europe) on short wave, 2 - 22 MHz.
300 to 1800 bit/s (BPSK, QPSK, 8PSK at 1800 symbols per second) in 3 kHz channels. Own
implementation; needs liquid-dsp (in the Raspberry Pi package, not in the Visual Studio build). Receive
only.

- **Tuning**: choose **HFDL** and take a channel from the frequency list (for example 8977, 10081,
  11312, 13276 or 17919 kHz; which bands are open depends on the time of day). The published channel
  frequency is the dial frequency in **USB**: the decoder sets USB and the wide SSB filter itself. An
  error of up to about 100 Hz is fine. A wire antenna of some metres helps; the ground stations send
  a squitter every 32 seconds.
- **One line per message**: time (UTC), the aircraft (ICAO address after a logon, else the number the
  ground station gave it, "AC n"), the direction (`->` to the ground station, `&lt;-` from it), the
  ground station number and what it is: logon, logoff, performance data (flight and position),
  frequency data, ACARS (registration, flight, label, message number and the text below, like the
  ACARS decoder).
- **Squitters** (the ground station's announcement with the two other stations it reports) are shown
  once every 5 minutes per station, with the bit rate and the signal-to-noise ratio of the frame.
- **Table**: the aircraft heard with flight, last position, ground station and time; below them the
  ground stations heard.
- **Status line**: frames decoded, how many passed the CRC, aircraft and ground stations, the bit rate
  and signal of the last frame.
- 300 bit/s frames still decode at about 0 dB signal-to-noise in 3 kHz, 1800 bit/s ones need about
  6 dB.

## UAT 978 MHz

UAT (Universal Access Transceiver) is the second ADS-B system of the **United States**: light aircraft
below 18 000 ft send their position on **978 MHz** instead of 1090 MHz, and ground stations send weather
and traffic information (FIS-B, TIS-B). It is not used in Europe: here you will only see "no frames".
1.04 Mbit/s, about 1.3 MHz wide. Own implementation, in every build. Receive only.

- **Tuning**: choose **UAT**; it tunes 978 MHz. The decoder reads the IQ signal itself (the whole
  2 MHz around the red line, an error up to about 150 kHz is fine): mode, filter and squelch do not
  matter.
- **Aircraft**: a line when an aircraft is first heard, when its callsign changes and at most every
  30 seconds after that: address (6 hex digits), callsign, altitude (GNSS when it reports a satellite
  altitude), "on ground", speed and track, climb or descent rate, position and signal.
- **Ground stations**: one line per station a minute with its position, the number of information
  frames and the numbers of the FIS-B products in them (for example 413 = text reports such as METAR
  and TAF). The products themselves are not decoded.
- **Table**: the aircraft with address, flight, altitude, speed, position, time last heard and signal.
- A frame needs about 8 dB signal-to-noise in the 2 MHz bandwidth.

## SELCAL

SELCAL (ICAO Annex 10) lets a ground station call one aircraft on the HF voice frequencies (and on VHF):
two pulses of about 1 s, each two tones at once out of 16 (letters A-S without I, N, O). The code is
written **AB-CD** and belongs to one aircraft (it is in its flight plan). Own implementation, in every
build. Receive only.

- **Mode**: **USB** is set when the decoder is chosen. Frequencies: the oceanic families (Shanwick, Gander,
  New York ...) such as 5598, 8864, 8891, 8906, 11279, 13306 and 17946 kHz. On VHF choose AM by hand.
- **Tuning**: on SSB the tones move with the tuning error; the decoder finds the error itself (up to
  150 Hz) and shows it: "(tuning +12 Hz)".
- **One line per call**: time (UTC), **SELCAL** and the code. The **table** keeps every code heard, how
  often, when last and the tuning error.
- **Status line**: the number of calls and **tone** while a pulse is being received.

## VOR

A VOR (VHF omnidirectional range, 108-117.95 MHz, AM) tells an aircraft on which **radial** it is: the
direction from the station, in degrees from the station's north (magnetic north for most stations). The
carrier carries a 30 Hz signal as AM whose phase depends on the direction, a 9960 Hz subcarrier with a
30 Hz reference as FM, and the station's identifier in Morse on 1020 Hz. Doppler VORs (DVOR) work the
other way round; the decoder handles both. Own implementation, in every build. Receive only.

- **Tuning**: choose **VOR** and put the red line on the VOR's carrier (the frequency on the chart, e.g.
  114.6 MHz); the decoder works up to a few kHz beside it. Mode AM is set, so the identifier and any
  voice can be heard.
- **Output**: a line with the time, the identifier (or "?"), the **radial** and the course **to the
  station** (radial + 180), when the radial changes by more than 1 degree and otherwise every 30 s;
  "spread" = how far the 1 s values in the 3 s average were apart (large = noise or reflections). A line
  "VOR identifier ABC" once the Morse identifier was heard twice the same.
- **Status line**: radial, course to the station, spread, identifier, the 30 Hz AM depth (about 30 %) and
  the subcarrier deviation (about 480 Hz). "no VOR signal" when either is missing.
- Accuracy: the receiver itself is better than 0.1 degree on a clean signal; on the ground reflections
  (buildings, terrain) can shift the radial by several degrees. A test VOR (VOT) gives the same phase in
  every direction (radial 0 / course 180 to the station).

## ILS localizer and glide slope

Tune the red line to a localizer (108.10-111.95 MHz, odd tenths) or to its paired glide slope (329.15-335.00 MHz)
in AM; PRESET lists all 40 pairs. The decoder compares the 90 Hz and 150 Hz tones and shows the difference in depth
of modulation (DDM) in micro-ampere of a cockpit needle (150 uA = full scale) and in per cent, with what a pilot
would do: fly left/right (localizer) or fly up/down (glide slope). The localizer's Morse identifier (1020 Hz)
appears once it was heard twice. The DDM is scaled with the nominal sum of the two tones (40 % / 80 %): exact on
the course, approximate far off it. On the ground you are usually far off the course or below the glide path.

## Marker beacons

Marker beacons on 75 MHz (AM) point straight up along the approach. The decoder reports which one it hears and
its keying: outer marker 400 Hz dashes, middle marker 1300 Hz dot-dash, inner (or fan / back course) marker
3000 Hz dots, and how long it was heard. In flight a marker lasts a few seconds; near the beacon on the ground
it is heard all the time.

## GBAS VDB

A GBAS ground station (precision approaches with GPS) sends its data as short D8PSK bursts (10.5 kBd) on a
25 kHz channel between 108.025 and 117.950 MHz, in time slots A-H of 62.5 ms, two frames per second. The decoder
demodulates every burst, corrects errors (training sequence code, Reed-Solomon), checks the CRCs and shows:
the station (4-letter GBAS ID) and its slots, the reference point (type 2: position, height, reference
receivers, accuracy designator, magnetic variation, maximum use distance), every approach (type 4: airport,
runway, CAT I / APV, route, RPDS and channel number, threshold position, glide path angle, crossing height,
course width, alert limits) and the pseudo-range corrections per satellite (types 1 and 11). The table lists
each station with its slots, message types, bursts per minute, SNR, offset and approaches; bursts that cannot be
decoded appear as "?". Slot letters come from the computer clock (keep NTP on). Put the red line on the channel.

## Inmarsat Aero

Aircraft over the oceans keep in touch through the Inmarsat satellites ("Classic Aero"). The ground stations
send continuously on a P channel near 1545 MHz (L band) to all aircraft: ACARS messages for the cockpit
(uplinks), log-on confirmations and the channels for satellite telephone calls. The decoder shows this
ground-to-aircraft side at 600 and 1200 bit/s (A-BPSK, about 1 or 2 kHz wide). Own implementation, in every
build. Receive only.

- **Antenna**: a patch or helix for 1.5 GHz pointed at the Inmarsat satellite (from Europe Alphasat at
  25 degrees east, or 3F2 / 4F2), with an LNA; an Inmarsat-C or Aero antenna also works. The signal is weak
  but steady.
- **Tuning**: choose **Inmarsat Aero (ACARS, 600/1200 bit/s)** and put the red line on a P channel (around
  1545.0-1545.2 MHz on a 2.5 kHz raster; look in the waterfall for a steady narrow signal). The decoder tries
  600 and 1200 bit/s at the same time and finds the signal up to about 2 kHz beside the red line. Mode USB
  is set (the signal itself is not audible as anything useful).
- **Output**: lines with the time (UTC) for:
  - **ACARS uplinks**: registration, the aircraft's 24-bit address (AES, the same as its ADS-B address),
    ground station, label, block and mode, then the text indented; messages of several blocks are joined.
  - **Log-on confirmed**: an aircraft logged on at a ground station.
  - **Voice channel**: a telephone call is set up: the receive and transmit frequency of the channel and
    its kind (safety or not). The call itself is not decoded.
  - **Satellite** and **Ground station** lines (once, and when they change): the satellite's number and
    position and the P / R channels of the ground stations.
  - Other user data as hex bytes.
- **Table**: every aircraft heard: address, registration, ground station, last ACARS label, number of
  messages and when it was last heard.
- **Status line**: the rate in sync, frequency offset, frames, signal units good / bad (CRC) and the ACARS
  count; while searching the offsets of the two rates.
- Needs about 5 dB Eb/N0 (the signal about 3 dB above the noise in its bandwidth).

## Limits

- ATN / CPDLC contents (X.25, CLNP, ASN.1 messages) are not decoded, only their length is shown.
- ACARS messages of several blocks are shown block by block (not joined).
- HFDL: the system tables, frequency data and uplink acknowledgements are named but not decoded
  further; the position packing of performance data is not yet checked against recordings.
- UAT: FIS-B products (weather radar, text reports) and TIS-B traffic are not decoded; the decoder has
  not been tried on real UAT signals (none in Europe).
- Inmarsat Aero: only the P channel (ground to aircraft) at 600 / 1200 bit/s; not the aircraft's own
  bursts (R / T channels), not 10500 bit/s, not the voice calls. The exact P channel frequencies are not
  listed: find them in the waterfall.
- ILS: the DDM is scaled with the nominal modulation depths (exact on the course only). GBAS: messages of types 1, 2, 3, 4 and 11 are shown; other types (5, 101, authentication) are only listed by number.
  only detected, their messages are not decoded.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
