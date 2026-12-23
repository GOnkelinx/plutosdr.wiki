Part of the [digital modes overview](Digital-modes). List group **Weather**.

## RS41

Vaisala RS41 radiosondes: the weather balloons that meteorological services launch two to four times a
day (in Belgium from Uccle, in the Netherlands from De Bilt). A sonde sends its position, height and
speed once a second on 400-406 MHz (GFSK, 4800 Bd) during the climb (to about 30 km) and the descent.

- **Tuning**: choose **RS41**, then put the red line on the sonde: a narrow signal that comes back every
  second in the waterfall, usually between 400 and 406 MHz. The decoder follows a sonde up to about
  10 kHz beside the red line (the crystal of a sonde drifts as it gets cold).
- **Output**: a line when a sonde is first heard and then every 10 s: time, serial number, frame
  number, GPS time, position, height above the ellipsoid, climb rate (negative = falling), speed and
  course over the ground, number of satellites and battery voltage; "(n bytes corrected)" when
  Reed-Solomon repaired errors.
- **Table**: every sonde heard with its last position, height, climb, speed and frame number.
- **Weather values**: the RS41 sends its sensor calibration in 51 pieces, one a second. After about a minute
  the line and the table show temperature, relative humidity and (RS41-SGP with pressure sensor) pressure;
  before that the line shows `calibration n/51`. Without a pressure sensor the humidity uses the pressure of the
  standard atmosphere at the GPS altitude.
- **Status line**: frames received, number of sondes, the last one with its SNR and frequency offset.
- An antenna for 70 cm and a clear view of the sky help: a sonde at 30 km altitude can be heard from
  several hundred kilometres away.

## M10 / M20

Meteomodem M10 and M20 radiosondes (Météo-France, also several other services and campaigns): 2-FSK
with Manchester coding at about 9600 symbols a second on 400-406 MHz, one frame a second.

- **Tuning**: choose **M10 / M20** and put the red line on the sonde, as for the RS41; the decoder
  follows it up to about 10 kHz beside the line. M10, M10+ (newer GPS) and M20 are told apart by the
  frame itself.
- **Output**: a line at the first frame and then every 10 s: time, type and serial number (as printed
  on the sonde, e.g. 908-2-21849), frame counter, GPS time (UTC), position, height, climb rate, speed and
  course, satellites (M10).
- **Table / status line**: as for the RS41.
- There is no error correction: one wrong bit loses the frame (a 16-bit check), so these sondes need a
  somewhat stronger signal than an RS41.

## DFM

Graw DFM-06/09/17 radiosondes (Germany, Czechia and other countries; the German weather service
DWD launches them): 2-FSK, 2500 bit/s Manchester on 400-406 MHz, short frames back to back.

- **Tuning**: choose **DFM** and put the red line on the sonde (a continuous signal in the waterfall).
- **Output**: a line at the first report and every 10 s: time, type (DFM-09, DFM-17, ...) and serial
  number, frame number, UTC time, position, height, climb rate, speed and course, satellites, and
  "(n bits corrected)" when the Hamming code repaired errors. The serial number comes in two halves in
  the configuration channel: the first reports show "?" until both halves were received twice.
- **Table / status line**: as for the RS41.

## RS92

Vaisala RS92-SGP, the RS41's predecessor (still launched in a few places): 2400 bit/s Manchester FSK, one
frame a second.

- **Tuning**: choose **RS92** and put the red line on the sonde (400-406 MHz); it follows up to about 10 kHz beside the line.
- **Shown**: serial number, frame number, GPS time; temperature, humidity and pressure once the 32 calibration
  pieces are in (about half a minute, `calibration n/32` until then).
- **No position**: the RS92 sends raw GPS measurements, not a position. Solving them needs the satellites'
  ephemeris from the internet; this decoder does not do that and says "position needs GPS ephemeris".

## iMet

InterMet iMet-1 and iMet-4 radiosondes (USA and other countries, mostly near 403 MHz): FM with 1200 Bd AFSK
tones (Bell 202), GPS and weather packets every second.

- **Tuning**: choose **iMet** and put the red line on the carrier; offsets up to about 10 kHz are fine.
- **Shown**: position, altitude, speed and climb (extended GPS packets), satellites, GPS time, pressure,
  temperature, humidity and battery voltage. The iMet sends no serial number, so it is listed as "iMet ?".

## LMS6 / LMS-X

Lockheed Martin (Sippican) LMS6 radiosondes: LMS6-403 at 400-406 MHz and LMS-X at 1680 MHz (National Weather
Service, USA). FSK 4800 symbols/s with a convolutional code (Viterbi decoding), one data frame a second.

- **Tuning**: choose **LMS6 / LMS-X** and put the red line on the sonde.
- **Shown**: serial number, frame counter, GPS time, position, altitude, speed, course and climb. Weather
  values are not decoded.

## MRZ-N1

Meteo-Radiy MRZ-N1 radiosondes (Russia and neighbouring countries): 1200 bit/s Manchester FSK, about three
frames a second.

- **Tuning**: choose **MRZ-N1** and put the red line on the sonde (400-406 MHz).
- **Shown**: time, position, altitude, speed, climb, satellites, temperature and humidity. The serial number
  (two numbers, `MRZ-N1 a-b`) appears after the two configuration frames that carry it (a few seconds).
- The format was worked out by radio amateurs; some fields may be wrong on other versions.

## Horus Binary (amateur balloons)

Radio amateurs fly small balloons ("high-altitude balloons") with a Horus Binary transmitter: 4FSK
at 100 Bd with 270 Hz between the tones, a few mW on 70 cm (**PRESET**: 434.199, 434.639 and 437.599 MHz dial, USB). A packet comes every
few seconds with the balloon's position, height, speed, temperature and battery voltage.

- **Tuning**: choose **Horus Binary** (mode USB), then tune so the four tones lie in the audio
  passband (about 500-2500 Hz): the red line about 1 kHz below the signal. The decoder looks for
  the tones itself.
- **Output**: a line per packet: time, payload number, packet number, GPS time, position, height,
  speed, satellites, temperature and battery voltage. The payload number is a callsign in the
  Horus payload list (payload_id_list.txt of Project Horus). Format v3 (ASN.1) is shown in hex.
- **Status line**: packets decoded, whether the modem is in sync and its SNR.
- The modem and error correction are horusdemodlib's (Project Horus, LGPL-2.1).

## Meteor-M LRPT (weather satellite pictures)

The Russian weather satellites Meteor-M N2-3 and N2-4 send pictures of the earth below them on 137.1 or
137.9 MHz while they pass over (a pass lasts 10-15 minutes, a few passes a day): LRPT, a digital
signal 120 kHz wide (OQPSK at 72000 symbols a second) with error correction (Viterbi and Reed-Solomon).

- **Antenna**: a 137 MHz antenna for satellites (turnstile, QFH or V-dipole) outdoors with a clear view
  of the sky; a vertical whip hears a pass only now and then. Pass times: a satellite tracking site or app.
- **Tuning**: choose **Meteor-M LRPT** and put the red line on 137.1 or 137.9 MHz (PRESET) before the
  pass begins. The Doppler shift (up to about 3.5 kHz) and the radio's own offset are followed by the
  decoder (up to about 20 kHz).
- **Picture**: builds up line by line while the frames come in; at half resolution (784 pixels wide,
  about 2 km a pixel). When channels 1 and 2 are sent (daytime), the picture is in colour (red and green
  from channel 2, blue from channel 1: land green-brown, sea dark blue, clouds white); otherwise the first
  channel in grey. A pass from south to north shows the picture upside down.
- **Output**: a line when the frames come in sync (with the spacecraft number and the frequency offset),
  when the channels sent are known and when the signal is lost.
- **Status line**: carrier lock, frequency offset, frames good / bad, picture lines and channels.
- Needs a signal of about 6 dB above the noise in 120 kHz (Es/N0); below that, lines go missing.

## Limits

- RS41, M10/M20, DFM, RS92, iMet, LMS6 / LMS-X and MRZ-N1; other types are not decoded.
- Temperature, humidity and pressure only for RS41, RS92, iMet and MRZ-N1 (not for M10/M20, DFM and
  LMS6); the RS92 shows no position (it needs GPS ephemeris).
- RS92, iMet, LMS6 and MRZ-N1, and the RS41 weather values, were tested with generated signals only so far.
- Meteor-M LRPT: only the 72k mode (not the interleaved 80k mode), the picture at half resolution, no
  map overlay or projection; NOAA APT and other satellites are not decoded.
- Receive only.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
