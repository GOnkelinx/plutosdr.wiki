Part of the [digital modes overview](Digital-modes). List group **Broadcast**.

## RDS-TMC

Traffic messages (Traffic Message Channel, ISO 14819) that many broadcast FM stations send in
their RDS data: traffic jams, accidents, closed roads, roadworks, weather on the road.

- **Tuning**: choose **RDS-TMC**, then put the red line on an FM station (88-108 MHz). The mode
  becomes **WFM**, so the station stays audible. Not every station carries TMC; in Belgium and
  the Netherlands it is mostly the public stations. The demo source's station on 100.0 MHz has a
  few test messages.
- **Output**: one line per message, in English (the standard ISO 14819-2 event list):
  what is going on, the location code with the number of its location table, the extent (how many
  locations further, with the direction + or -), how long it lasts, speed limit, start / end time
  and diversion advice. A message is repeated by the station every few minutes; a line is written
  only when it is new or was not heard for 15 minutes.
- **Table**: every message heard, newest first: when it was last heard and how many times.
- **Status line**: station name and PI code, then the TMC service: provider name, location table,
  service number and the number of messages; "no TMC service seen yet" while only plain RDS comes
  in.

### On the screen: RDS-TMC on the demo station (100.0 MHz)

![On the screen: RDS-TMC on the demo station (100.0 MHz)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_rds_tmc.png)

| No. | What | What it does |
|---|---|---|
| **1** | Header | Station, TMC table and service, how many messages. |
| **2** | Table | The traffic messages, newest first: when heard, how often, the text. |
| **3** | Text | Every message as it comes in. |

## DRM

Digital Radio Mondiale is digital broadcasting on long, medium and short wave: OFDM in 4.5 to 20 kHz
channels with four robustness modes (A for ground wave up to D for difficult short-wave paths). Own
implementation (audio through FAAD2), in every build. Receive only. The decoder shows **what is on the air**
and plays the **audio** of the first AAC service on the speaker / headset.

- **Tuning**: choose **DRM** and set the red line on the station's published frequency (the centre of the
  DRM channel); an error of up to about 1 kHz is fine. The decoder reads the IQ signal itself (48 kHz around
  the red line): mode, filter and squelch do not matter.
- After a few seconds: "DRM signal found" with the robustness mode and the frequency error. Then one line
  per service whenever its description changes: station name (label), service identifier, language and
  country, programme type, audio coding (AAC or xHE-AAC, SBR, mono / stereo, sampling rate), bandwidth,
  MSC constellation (16- or 64-QAM) and bit rate. The station's clock (UTC) once a minute when it sends it.
- **Table**: the services of the multiplex (usually one) with identifier, name, programme type, language,
  audio and bit rate.
- **Audio**: after the SDC has been read (the stream lengths are in it) the MSC is decoded every 400 ms
  and the AAC frames go to the AAC decoder. The sound starts about 1.5 s (short interleaving) to 3 s (long
  interleaving) after the first line, plus 0.6 s buffer. A frame that fails is replaced by silence;
  after 1 s without sound the buffer is filled again. Volume as usual.
- **Status line**: mode, bandwidth, signal-to-noise ratio, frequency error, how many FAC blocks
  (every 400 ms) and SDC blocks (every 1.2 s) were decoded, and how many audio frames were good / bad.
- The FAC (mode, bandwidth, service identifier) is read down to about 6 dB signal-to-noise in the DRM
  bandwidth, the SDC (name, language, audio) from about 6 dB (4-QAM) or 10 dB (16-QAM). The audio needs
  about 13 dB with 16-QAM and about 24 dB with 64-QAM (most short-wave stations send 16-QAM).
- "searching for a DRM signal": no DRM there, or the red line is not on the channel centre.

## DRM+

DRM+ (DRM robustness mode E) is the 100 kHz wide VHF version of DRM (bands I, II and III). Put the red line on the
channel centre (a 10 kHz raster frequency). The decoder finds the signal by itself (frequency error up to +-12 kHz),
then decodes the FAC every 100 ms and the SDC every 400 ms: station label, service ID, language, country, programme
type, audio coding, bit rate and the station's clock.
The first audio service is played (AAC, also with SBR and parametric stereo; played as mono). Sound starts about
1.5 s after the station information (the time interleaver and a short buffer). The status line counts good and bad
audio frames. xHE-AAC is not supported: the status line then says "xHE-AAC audio not supported".
The station information needs about 5 dB SNR; audio needs about 8 dB (4-QAM) to 15 dB (16-QAM, high code rate).

## DCF77 time signal

**Time signals** (list group **Time signals**; this applies to DCF77 and the stations below). Time signal
stations send the exact second and (most of them) date and time. LF stations (DCF77, MSF, TDF) are below the
ADALM-Pluto's range (it starts at 70 MHz): use an upconverter, a LimeSDR, or an RTL-SDR in direct sampling
mode. Tune USB about 1 kHz below the carrier (the usual frequencies already do this), so the carrier is heard
as a steady tone; the decoder finds the tone itself and follows it.
The status line shows the tone, "seconds locked" with how long, the signal quality (contrast of the second
pulses, 0-100 %), the second of the minute and the number of decoded minutes. The first time appears after
one to two full minutes. Every minute is checked (parity, ranges, weekday) before it is shown.

DCF77, Mainflingen (Germany), 77.5 kHz: dial 76.5 kHz USB. Shows date, weekday, CET/CEST and UTC, plus the
flags summer time change, leap second and transmitter fault (call bit).

## MSF time signal

MSF, Anthorn (UK), 60 kHz: dial 59 kHz USB. Shows date, weekday, GMT/BST and UTC, summer time change and DUT1
(UT1 - UTC in 0.1 s). See [DCF77](Decoders-broadcast#dcf77-time-signal) for what all time signal decoders have in common.

## TDF (ALS162) time signal

TDF (ALS162), Allouis (France), 162 kHz: dial 161 kHz USB. The time code is a small phase modulation of the
carrier, so it needs a steady signal (no fading of the tone frequency); shows date, CET/CEST, UTC, holidays,
leap second warning.

## WWV / WWVH time signal

WWV (Colorado) and WWVH (Hawaii) on 2.5, 5, 10, 15, 20 (and 25) MHz in AM. Decodes the 100 Hz subcarrier
time code: UTC date and time, DUT1, US daylight saving time and leap second flags. The minute tone (1000 Hz or
1200 Hz) tells which station is heard; when both come in at once the code is usually unreadable.

## RWM time signal

RWM (Moscow) on 4996, 9996 and 14996 kHz: dial 1 kHz lower in USB. No date code: shows the second lock and
every minute with 1 pulse/s the DUT1 and dUT1 values (UT1 - UTC) from the doubled pulses. Periods with 10
pulses/s and the unmodulated carrier (minutes 0-8 and 30-38) give no DUT1.

## BPM time signal

BPM (Pucheng, China) on 2.5, 5, 10 and 15 MHz in AM. Shows the second lock, whether UTC pulses (10 ms) or UT1
pulses (100 ms) are sent, the minute markers, and when the UT1 pulses start, how far they lie from the UTC
pulses (modulo one second; the UTC pulses are sent 20 ms early). The BCD time code of BPM is not decoded.

## Limits

- **Locations are numbers**: the national location tables (which name the roads and exits) are not
  free and are not included.
- **Encrypted services**: some countries encrypt the locations (location table 0); the messages are
  shown with "Location encrypted".
- The event list (assets/tmc in the program folder) comes from the OpenStreetMap wiki; when it is
  missing the status line says "event list not found" and only event numbers are shown.
- Receive only.
- DRM: xHE-AAC audio (newer stations: the line shows "xHE-AAC") is not decoded, nor are hierarchical
  64-QAM, text messages and data services; DRM+ (mode E, VHF): AAC audio, not xHE-AAC. Tested with
  generated signals only so far (the AAC decoder itself only on the code level).
- Time signals: the BPM time code is not decoded and RWM sends no date (only the second lock and DUT1);
  the LF stations need an SDR that reaches LF.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
