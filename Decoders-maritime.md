Part of the [digital modes overview](Digital-modes). List group **Maritime**.

Coast-station broadcasts and calls of the maritime safety system (GMDSS). On MF/HF the
dial is put 1 kHz below the assigned frequency in USB, so the signal lands on 1000 Hz audio:
the frequencies in the **PRESET** list already are. The decoders come from x6100_gui (the
VHF DSC demodulator is own code); they are in every build. Receive only.

## On the screen: NAVTEX

![On the screen: NAVTEX](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_navtex.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status | Whether a signal was found. |
| **2** | PRESET | 518 kHz, 490 kHz and the others. |
| **3** | Text | The messages. |

## NAVTEX

Navigational and meteorological warnings: SITOR-B (FEC), 100 baud, 170 Hz shift.

- **Mode**: **USB**.
- **Frequencies (dial)**: 517.0 kHz (518 kHz international, English), 489.0 kHz (490 kHz
  national language) and 4208.5 kHz (4209.5 kHz HF NAVTEX).
- **Tuning**: on the listed dial frequency; the decoder follows up to about +-80 Hz of
  mistuning (AFC).
- **Output**: the message text as it comes in, each message starting with its "ZCZC"
  header (station letter, subject letter, number) and ending with "NNNN". A line ends when
  the transmission ends.
- **Status line**: "searching for signal", or "sync" with the AFC offset in Hz.
- 490/518 kHz and the HF frequencies are below the range of the ADALM-Pluto (70 MHz and
  up): use an HF upconverter in front of the SDR with a transverter profile (negative LO),
  see [Transverter](Settings-Transverter).

## DSC (MF/HF)

Digital Selective Calling on MF/HF: 100 baud FSK, 170 Hz shift. Distress, urgency, safety
and routine calls between ships and coast stations.

- **Mode**: **USB**.
- **Frequencies (dial)**: 2186.5, 4206.5, 6311.0, 8413.5, 12576.0 and 16803.5 kHz (the
  distress and safety watch frequencies 2187.5 ... 16804.5 kHz minus 1 kHz).
- **Tuning**: on the listed dial frequency; tolerates about +-60 Hz.
- **Output**: per call the category and format, "(not verified)" when the error check
  failed, from whom to whom (MMSI with country or coast station), what the call means and
  its fields (position, time, nature of distress, channel ...).
- **Status line**: the number of calls received.

## DSC VHF channel 70

DSC on VHF channel 70 (156.525 MHz): 1200 baud AFSK (1300/2100 Hz) on FM, the same calls as
on MF/HF.

- **Mode**: **FM** (narrow) is set when the decoder is chosen.
- **Frequency**: 156.525 MHz.
- **Output** and **status line**: as for DSC (MF/HF); "receiving a call" while one comes in.

## ATIS (inland waterways)

On the inland waterways (Rhine, Belgium, the Netherlands, ...) every marine VHF radio sends a short
data burst at the end of each transmission: the ATIS code of the ship (10 digits: 9, the country code
of 3 digits, then 6 digits). It is DSC on 1200 Bd (format 121), so it sounds like a short burp.

- **Tuning**: NFM on the channel you listen to; PRESET lists channels 13, 10, 77, 16 and the nautical
  information channels.
- **Output**: `ATIS 9205123456  Belgium` (the country from the code), with "(not verified)" when the
  error check failed.
- The decoder **DSC VHF channel 70** shows ATIS bursts too.

## 406 MHz distress beacons (COSPAS-SARSAT)

EPIRBs (ships), ELTs (aircraft) and PLBs (persons) send a 0.5 s burst on 406.0-406.1 MHz every 50 s
when they are activated, and once when they are tested (self-test). The burst is 400 bit/s
biphase phase modulation with the beacon's identity and, in most new beacons, its GPS position.

- **Tuning**: NFM on 406.050 MHz; the decoder looks at 128 kHz around the red line (405.986-406.114 MHz, the whole band)
  and finds every burst in it by itself. An antenna with a clear view of the sky or the sea helps;
  a burst from a beacon a few km away is easy, satellites are not received.
- **Output**: country, kind of beacon and protocol, identity (MMSI, aircraft address, serial number,
  ...), position when the beacon sends one (with "internal GPS"/"external GPS"), the 15-hex beacon
  ID and the whole message in hex. A **SELF-TEST** burst is marked as such: it is not a distress.
  "(n bits corrected)" when the error correction repaired the message.
- The 15-hex ID can be checked with the official beacon decoder of COSPAS-SARSAT.
- A real distress (no SELF-TEST) must never be ignored: tell the rescue centre (MRCC/JRCC).
- **Status line**: bursts heard and beacons decoded.

## AIS ship tracking

Ships, base stations and buoys send their identity, position, speed and course on two VHF channels:
A = 161.975 MHz and B = 162.025 MHz (GMSK 9600 Bd). Own implementation, in every build. Receive only.

- **Tuning**: put the red line on **162.000 MHz**, between the two channels: the decoder receives
  both at once (from the IQ signal, not from the audio). The status line asks for it when the red line
  is elsewhere. The squelch does not matter.
- **One line per message**: time (UTC), channel, MMSI (9-digit identity), then what it says:
  **class A** / **class B** position (latitude, longitude, speed in knots, course, navigational status),
  **ship data** (name, callsign, type, destination), **base station**, **aid to navigation** (buoy,
  light), or the message type. Below it the message as an NMEA **!AIVDM** sentence, the form that
  chart plotters and programs such as OpenCPN read.
- **Table** above the text: the ships heard (at most 80 on show, the last heard on top): MMSI, name
  (callsign), time last heard, type, position, speed / course. Names and types come from the ship data
  messages, which a ship sends every few minutes.
- **Status line**: "no messages", or the number of messages and ships, per channel.
- **Range**: on a roof antenna typically 20-40 km to ships, further to high coast stations.

## Inmarsat-C EGC (SafetyNET)

Inmarsat-C is the satellite messaging system of ships. Every ocean region has a network coordination
station (NCS) that sends a continuous common channel from the satellite: BPSK at 1200 symbols a second
on 1537-1542 MHz. Besides signalling, it carries the EGC broadcasts: SafetyNET (navigational and
meteorological warnings, distress relays, search and rescue, the satellite version of NAVTEX) and FleetNET
(messages to groups of ships).

- **Receiving**: an L-band antenna (a patch or a small helix for 1.5 GHz, pointed at the satellite in the
  south; a low-noise amplifier helps a lot). From Europe: 1537.10 MHz (IOR, 25 degrees east) and
  1541.45 MHz (AOR-E). The radio must reach 1.5 GHz (Pluto, LimeSDR, HackRF, RTL-SDR).
- **Tuning**: choose **Inmarsat-C EGC** and put the red line on the channel (PRESET). The decoder searches
  the carrier itself up to 12 kHz beside the line (the crystal error of the radio is about 1.5 kHz per
  ppm at this frequency) and needs a few seconds to lock; a frame lasts 8.64 s.
- **Output**: a line per EGC message: time, priority (routine, safety, urgency, distress), kind of
  message (NAVAREA / METAREA warning, coastal warning, SAR, FleetNET, ...), message number and address
  (hex), then the text. A message that is sent again (repeats are usual) is shown once an hour.
  "incomplete" means that a part was not received.
- **Status line**: carrier, frames decoded with their bit error rate, ocean region and station of the
  bulletin board, frame number and the number of EGC messages.
- Works from about 2 dB signal-to-noise per symbol (Es/N0).

## SITOR-B (FEC)

SITOR-B (also called NBDP FEC or AMTOR-B) is the one-way telex of maritime broadcasts: 100 Bd, 170 Hz
shift, every character sent twice. This decoder prints the plain text of any SITOR-B station, without
the NAVTEX message handling. Tune in USB 1 kHz below the station's frequency (the preset list has the
HF maritime safety information frequencies 4210.5 to 26100.5 kHz). Both polarities are tried, so LSB
or a reversed station also works; the status line says "(reversed)" then. The AFC follows up to
+-80 Hz of mistuning. A line starts with the UTC time when a transmission is found.

## SITOR-A (ARQ)

SITOR-A (AMTOR-A) is the two-way telex mode: the sending station transmits blocks of three characters
every 450 ms and the receiving station answers each block with a short control signal. Listening to
one side, this decoder finds the block rhythm and prints the text of the sending station, the
4-letter selective call at the start of a link ("Selective call QCXT"), a change of direction and the
end of the communication. A block that is sent again because the other side asked for it is printed
once (best effort: a real repeated block of text is then also dropped); a damaged block that is not
repeated shows '*'. After a change of direction the other station is searched for (if it can be
heard). Tune in USB 1 kHz below the frequency; pull-in about +-40 Hz, then the AFC follows.

## DGPS beacons

Maritime DGPS beacons (283.5-325 kHz) send GPS corrections (RTCM SC-104 v2) in MSK at 50, 100 or 200 bit/s.
This band is below the Pluto's range: use an upconverter (with a transverter profile), a LimeSDR, or an
RTL-SDR in direct sampling mode, and a long wire or loop antenna. Put the red line within 1.9 kHz of the
beacon; the decoder finds the bit rate and carrier itself. It shows the reference station number and health,
the message types, the corrections per satellite (table: correction, rate, IOD, UDRE, age), the station
position (type 3), the almanac of nearby beacons (type 7) and text messages (type 16). Single bit errors
in a word are corrected by the parity code.

## Settings

None of the maritime decoders has settings (NAVTEX, SITOR, DSC, ATIS, 406 MHz beacons, AIS,
Inmarsat-C, DGPS). Noise blanker and noise reduction are off while a decoder
runs.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
