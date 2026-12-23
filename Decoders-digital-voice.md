Part of the [digital modes overview](Digital-modes). List group **Digital voice**.

Digital voice on the 2 m and 70 cm amateur bands: the decoder shows who is talking and plays
the decoded speech. Receive only.

## On the screen: DMR

![On the screen: DMR](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_dmr.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status | Signal, time slot and voice decoder. |
| **2** | Text | Who is talking to which group. |
| **3** | PRESET | Tune exactly to the channel: type it here. |

## Common to all

- **Mode**: **FM** (narrow) is set when the decoder is chosen. The decoder takes the raw FM
  discriminator (without de-emphasis, filtering or squelch), not the audio.
- **Tuning**: on the channel frequency (repeater output or simplex channel). The decoder
  measures the symbol levels and the tuning offset on every sync word, so a small offset
  does not matter.
- **Frequencies**: 145.375 and 433.450 MHz are listed as examples (simplex calling
  channels); type the frequency of your local repeater with **Custom frequency...**.
- **Speech**: while a valid signal of this mode is received (and 0.5 s after it) the
  decoded speech is played instead of the receiver audio: silence for an idle repeater, an
  encrypted call or the other DMR time slot, so the digital buzz is never heard. Without a
  DV signal the normal (squelched) FM audio plays, so an analogue station on the same
  channel is still heard.
- **Vocoder**: the speech is decoded in software by mbelib (default) or by an AMBE-3000
  dongle (ThumbDV, DV3000) on a USB serial port. When the dongle cannot be opened or stops
  answering, the decoder falls back to mbelib and says so in the status line.
- **Status line**: the state of the receiver (for example "DMR repeater", "D-STAR: voice",
  "YSF: no signal") and, after a |, the vocoder ("mbelib", "dongle ThumbDV on COM5" ...).
- **Filters**: a transmission that a filter (below) leaves out prints nothing and plays
  silence.

## DMR

DMR Tier II (MotoTRBO and others): 4FSK 4800 baud, two TDMA time slots on one 12.5 kHz
channel. Repeater, mobile and direct (simplex) signals are recognised.

- **Output**: one line per call: the time slot, TG (group call) or "to" (private call) with
  the destination ID, "from" with the source ID; marked "(for you)" when a private call goes
  to your own DMR ID, "(emergency)" and "(encrypted)" where applicable. Talker alias and
  CSBK calls/answers on lines of their own.

**Settings** (the side panel, page **Settings**, part **DMR**):

- **Time slot**: Both (default), TS1 or TS2. Only for repeater/direct TDMA signals.
- **Colour code**: All (default) or CC 0-15: bursts with another colour code are ignored.
- **Talkgroups (empty = all)**: only group calls to these IDs are shown and played,
  separated by commas, e.g. 206,2061,9. Private calls to your own ID always pass.
- **Own DMR ID**: your DMR ID (e.g. 2060123); a private call to it gets "(for you)".

## D-STAR

D-STAR (Icom, JARL): GMSK 4800 bit/s, speech with AMBE. The header at the start of a
transmission carries the callsigns.

- **Output**: "D-STAR MY &lt;callsign>/&lt;suffix> UR &lt;destination>", with RPT1 and RPT2 when the
  transmission goes through a repeater; "(for you)" when UR is your own callsign (MENU >
  Settings > Station). The slow-data text message on a line of its own ("D-STAR text: ...").
  A transmission whose header was missed is shown as "D-STAR (without header)".

**Settings** (the side panel, page **Settings**, part **D-STAR**):

- **D-STAR repeater (empty = all)**: only transmissions whose RPT1 or RPT2 is this
  repeater, e.g. ON0LB  B (callsign, space, module letter; without a module letter any
  module). While it is set, transmissions without a received header are muted.
- Own callsign: MENU > Settings > Station, **Callsign** (a /suffix is ignored).

## C4FM (YSF)

Yaesu System Fusion: C4FM 4800 baud. Speech is decoded in the voice modes V/D1, DN (V/D
mode 2) and VW (Voice Wide); a data-mode transmission is only shown as "data".

- **Output**: "YSF &lt;mode> from &lt;callsign>", with "to", "via" (repeater) and the DG-ID when
  present.

**Settings** (the side panel, page **Settings**, part **C4FM**):

- **DG-ID**: All (default) or 1-99: only transmissions with this DG-ID.

## NXDN48

NXDN48: 4FSK at 2400 baud in a 6.25 kHz channel (Kenwood NEXEDGE, Icom IDAS; also licence-free
446 MHz radios). Conventional channels only.

- **Mode** and **tuning**: FM, the raw discriminator, as above. The example frequency is
  446.10625 MHz (digital PMR446 channel 1).
- **Output**: "NXDN group call 1234 -> 567 RAN 5" (call type, source unit, destination
  group or unit, the RAN = radio access number, like a colour code), "(encrypted)" when the call
  is encrypted, and "NXDN end of transmission". The identities come from the call header or,
  when you tune in late, from the slow control channel within 4 frames (0.32 s); the speech
  plays at once.
- **Speech**: AMBE+2 (as DMR), through mbelib or the AMBE dongle (see below).
- **Status line**: the call, "NXDN RAN n" or "no signal".

## dPMR

dPMR (ETSI TS 102 490 / 102 658): 4FSK at 2400 baud in 6.25 kHz, the digital PMR446 radios
(446.1 - 446.2 MHz) and licensed dPMR.

- **Mode** and **tuning**: FM, the raw discriminator. Example frequencies: the first digital
  PMR446 channels (446.103125, 446.109375, 446.115625, 446.121875 MHz).
- **Output**: "dPMR 0000042 -> 1234567 CC 17": own ID -> called ID (7 digits, as the radios show
  them), colour code, "(data)" for a data call, "(scrambled)" for the manufacturers' voice
  scrambling, and "dPMR end of transmission". Joined late, the IDs follow within one superframe
  (0.32 s); the speech plays at once.
- **Speech**: AMBE+2, through mbelib or the AMBE dongle. Scrambled calls play silence.
- **Status line**: the call, "dPMR CC n" or "no signal".

## M17

M17 is an open digital voice mode (4FSK, 9.6 kbit/s, Codec2 speech) on 2 m and 70 cm. Own
receiver, the speech through the Codec2 library.

- **Mode** and **tuning**: as above (FM, the raw discriminator). The example frequencies are
  433.475 / 439.575 and 144.825 MHz; use your local repeater or reflector link.
- **One line per transmission**: time (UTC), source > destination ("@ALL" = everybody, "#..." a
  group), voice / data / voice + data, CAN (channel access number, like a CTCSS tone),
  "(encrypted)", and the text the station sends in the header between quotes. At its end:
  the source and how long it lasted. A transmission joined late is shown as soon as its header
  has come in through the frames (within 0.24 s).
- **Speech**: Codec2 at 3200 bit/s. A build without the Codec2 library shows the lines but plays
  silence. Encrypted transmissions play silence.
- **Status line**: "receiving N0CALL, 2.4 s", "last heard: ..." or "no signal".
- Packet data (M17 packet mode) is noticed but not decoded.

## FreeDV

FreeDV is digital voice on HF (and VHF) in an SSB channel, from the Codec2 project. Modes
**700D**, **700E** and **1600**: pick the one the station sends (700D is the most common, 700E
for fast fading, 1600 the oldest). Needs the Codec2 library (in the Raspberry Pi package; not in
the Visual Studio build on Windows).

- **Mode**: **USB**, set when the decoder is chosen, with the wide filter (100 Hz - 4.1 kHz).
- **Frequencies**: 14.236 MHz is the usual calling frequency; also 3.625, 7.177, 21.313 and
  28.330 MHz. Tune the dial to the frequency (the signal is 1.0 - 2.0 kHz above it).
- **Speech**: played while the modem is in sync (and 0.5 s after); otherwise the normal receiver
  audio.
- **Text**: the station's text message (often its callsign), one line when it is complete;
  "signal" when the modem finds sync.
- **Status line**: "sync, SNR 6 dB" or "no signal".

## P25 phase 1

**P25 (identities, trunking)**: APCO Project 25 phase 1 (C4FM, 4800 Bd, 12.5 kHz) in NFM.
Shows the NAC of every transmission and who talks to whom: the talkgroup, the source and destination unit IDs, and whether the speech is encrypted (algorithm and key ID).
On a control channel it lists the network (WACN, system), the site (RFSS, site), the neighbour sites, the channel tables, and channel grants with their frequencies.
Speech (IMBE) is not decoded; you hear the normal NFM audio.
Phase 2 (TDMA) and CQPSK/LSM simulcast sites are not supported.

## Speech settings

The side panel, page **Settings**, part **Voice decoding**. It is shown with DMR, D-STAR and C4FM;
NXDN48 and dPMR have no settings page but use the same choice (set it once with one of the other
three):

- **Voice D-STAR/DMR/C4FM**: **mbelib (software)** (default) or **AMBE dongle (ThumbDV,
  DV3000)**.
- **Dongle port**: the serial port of the dongle ("no serial port found" = none plugged in).
  The GPS (MENU > Settings > Station) never uses this port.
- **Dongle speed**: 460800 baud (ThumbDV, default) or 230400 baud (DV3000).

A change takes effect at once (the decoder is started again).

## Limits

- Receive only: the program does not send DMR, D-STAR, C4FM, NXDN, dPMR, M17 or FreeDV.
- No trunking (DMR Tier III, Capacity Plus, NXDN trunking, dPMR mode 3), no P25 speech or phase 2, no NXDN96.
- M17 packet data is not decoded; FreeDV: only 700D, 700E and 1600.
- Encrypted calls are shown but play silence.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
