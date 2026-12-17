Part of the [digital modes overview](Digital-modes). List group **Digital voice**.

Digital voice on the 2 m and 70 cm amateur bands: the decoder shows who is talking and plays
the decoded speech. Receive only.

## On the screen: DMR

![On the screen: DMR](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_dmr.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status | Signal, time slot and voice decoder. |
| **2** | Text | Who is talking to which group. |
| **3** | FREQUENCY | Tune exactly to the channel: type it here. |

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

**Settings** (MENU > Settings > Digital, part **DMR**):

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

**Settings** (MENU > Settings > Digital, part **D-STAR and C4FM**):

- **D-STAR repeater (empty = all)**: only transmissions whose RPT1 or RPT2 is this
  repeater, e.g. ON0LB  B (callsign, space, module letter; without a module letter any
  module). While it is set, transmissions without a received header are muted.
- Own callsign: MENU > Settings > Station, **Callsign** (a /suffix is ignored).

## C4FM (YSF)

Yaesu System Fusion: C4FM 4800 baud. Speech is decoded in the voice modes V/D1, DN (V/D
mode 2) and VW (Voice Wide); a data-mode transmission is only shown as "data".

- **Output**: "YSF &lt;mode> from &lt;callsign>", with "to", "via" (repeater) and the DG-ID when
  present.

**Settings** (MENU > Settings > Digital, part **D-STAR and C4FM**):

- **C4FM DG-ID**: All (default) or 1-99: only transmissions with this DG-ID.

## Speech settings

MENU > Settings > Digital, at the top (for all three modes):

- **Voice D-STAR/DMR/C4FM**: **mbelib (software)** (default) or **AMBE dongle (ThumbDV,
  DV3000)**.
- **Dongle port**: the serial port of the dongle ("no serial port found" = none plugged in).
  The GPS (MENU > Settings > Station) never uses this port.
- **Dongle speed**: 460800 baud (ThumbDV, default) or 230400 baud (DV3000).

A change takes effect when the settings dialog closes (the decoder is started again).

## Limits

- Receive only: the program does not send DMR, D-STAR or C4FM.
- No trunking (DMR Tier III, Capacity Plus), no NXDN, P25 or dPMR.
- Encrypted calls are shown but play silence.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
