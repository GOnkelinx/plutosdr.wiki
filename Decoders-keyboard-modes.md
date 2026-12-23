Part of the [digital modes overview](Digital-modes). List group **Keyboard**.

Live typed text, one station at a time. All these decoders use **USB** (set when the
decoder is chosen; audio passband about 250-2750 Hz) and listen at a fixed audio frequency:
the station must sit that far above the red line. In the waterfall the signal is then a
little to the right of the red line. Receive only.

## On the screen: RTTY

![On the screen: RTTY](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_rtty.png)

| No. | What | What it does |
|---|---|---|
| **1** | Spectrum and waterfall | Put the red line just beside the signal, so that its tones fall in the audio spectrum. |
| **2** | Audio spectrum | The tones of the signal must be visible here. |
| **3** | Status | The tone found and the quality of the signal. |
| **4** | Filter | RTTY filter 2.4 kHz, 500 or 250 Hz. Tap = choose, mouse wheel = next. |

## BPSK31, BPSK63, BPSK125

PSK31 and its faster versions: binary phase shift keying with Varicode, 31.25, 62.5 or 125
baud, 60-250 Hz wide. Own implementation.

- **Tuning**: the decoder looks at **1000 Hz audio**: put the red line 1 kHz below the
  station (signal 1 kHz to the right of the line). It searches +-100 Hz around that and locks
  on the strongest signal, so a rough setting is enough.
- **Frequencies (dial, USB)**: 1.838, 3.580, 7.040, 10.142, 14.070, 18.100, 21.070, 24.920,
  28.120 and 50.290 MHz. Activity is usually spread over the first 1-3 kHz above these.
- **Status line**: the frequency of the locked signal in the audio, the quality in % and
  "searching" while there is no signal.

## QPSK31, QPSK63

The quadrature version of PSK31/63 with a convolutional code: fewer errors on a fading
signal. Same tuning, frequencies and status as BPSK. A QPSK signal looks the same as BPSK in
the waterfall; choose the decoder that matches the station.

## RTTY 45 Bd and 75 Bd

Amateur radioteletype: 2-tone FSK, 170 Hz shift, Baudot (ITA2) with the US figures set,
45.45 or 75 baud.

- **Tuning**: the centre between mark and space at **1000 Hz audio** (red line 1 kHz below
  the middle of the two tones); searched +-100 Hz.
- **Frequencies (dial, USB)**: 3.590, 7.045, 14.080, 21.080 and 28.080 MHz.
- **Mark and space**: mark is the higher tone in the audio (the normal case with USB). If a
  station only gives garbage, try **RTTY reverse** (see below).
- **Unshift on space**: after a space the decoder goes back to letters (usual for amateur
  RTTY; it limits the damage of a lost FIGS/LTRS character).
- **Status line**: as for PSK.

## RTTY DWD weather

The weather broadcasts of the Deutscher Wetterdienst (DWD, Pinneberg): RTTY 50 baud, 450 Hz
shift, international ITA2 figures.

- **Frequencies (dial, USB)**: 4.582, 7.645, 10.0998, 11.038 and 14.4663 MHz. These are the
  assigned frequencies minus 1 kHz, so the signal lands on 1000 Hz audio.
- Otherwise as RTTY above (same **RTTY reverse** setting).

## Olivia

Olivia: MFSK with strong error correction, readable well below the noise; slow (about 1-2
characters per second). One list entry per submode
(tones/bandwidth in Hz): **Olivia 8/250**, **Olivia 8/500**, **Olivia 16/500** and
**Olivia 32/1000**. Choose the submode the station uses; it is not detected automatically.

- **Tuning**: the centre of the signal at **1500 Hz audio** (red line 1.5 kHz below the
  middle of the signal); the decoder searches +-125 Hz.
- **Frequencies (dial, USB)**: 3.583, 7.072, 10.141, 14.072, 18.104, 21.072 and 28.122 MHz
  (the commonly published Olivia channels; activity varies by submode and region).
- **Status line**: "searching", or "sync" with the frequency error in Hz and a quality
  figure Q.

## Contestia

Contestia: a faster relative of Olivia with a smaller character set (6-bit characters, no
lower case). Submodes
**Contestia 4/250**, **8/250**, **8/500**, **16/500** and **32/1000**. Tuning, frequencies and
status as Olivia.

## MFSK16, MFSK32

MFSK16 (16 tones, 15.6 baud, 316 Hz wide) and MFSK32 (faster, wider): good on fading HF
paths.

- **Tuning**: the centre of the signal at **1500 Hz audio**; searched +-125 Hz.
- **Frequencies (dial, USB)**: 3.584, 7.073, 14.073 and 21.073 MHz.
- **Status line**: "sync" or "searching", the frequency error in Hz and a quality figure Q.

## DominoEX, THOR

18-tone modes from fldigi. Every character is sent as steps from one tone to the next (IFK+),
so a slightly mistuned or drifting signal still reads.

- **DominoEX 4, 5, 8, 11, 16, 22**: the number is the speed (about baud); no error
  correction, the fastest are good for everyday QSOs.
- **THOR 4, 5, 8, 11, 16, 22**: the same tones with error correction (as MFSK): slower to
  start, but much more robust on noisy or fading paths.
- **Tuning**: none needed: the decoder finds the 18 tones anywhere between 200 and 3000 Hz
  audio. Keep one signal in the passband.
- **Frequencies (dial, USB)**: 3.583, 7.078, 10.142 and 14.078 MHz (activity is low; often
  announced on the PSK frequencies).
- **Status line**: "sync" or "searching", the audio centre of the signal in Hz and a quality
  figure Q.
- The first character or two of a transmission can be lost while the decoder settles; THOR
  shows its text with a delay of a few seconds (the error correction needs it).
- Not decoded: THOR 25x4, 50x1, 50x2, 100 and the secondary (idle) text.

## MT63

64 carriers side by side with strong error correction and time interleaving: very robust against
noise, fading and interference, used by emergency-communication nets. The receiver is fldigi's.

- **MT63-500, -1000, -2000**: the bandwidth in Hz (5, 10 or 20 characters per second); **S** =
  short interleave, **L** = long (twice the delay, better against long fades). The transmitter's
  choice must be matched.
- **Tuning**: the centre of the signal on **1500 Hz audio** (fldigi's default); the receiver
  follows an offset of some tens of Hz by itself.
- **Frequencies (dial, USB)**: 3.583, 7.040 and 14.109 MHz (activity varies per region and net).
- **Status line**: "sync" or "searching", the frequency offset in Hz and the signal-to-noise
  ratio seen by the error correction. Text is only shown above about 5 dB there (noise alone
  would give random characters).
- The text appears a few seconds after it was sent (the interleaving needs it); the first
  characters of a transmission can be lost while the receiver locks.
- Characters 128-255 (fldigi's 8-bit mode) are shown as Latin-1.

## Feld Hellschreiber

Feld Hell: an on/off keyed carrier that "draws" the letters, 2.5 characters per second, as
on the original teleprinter. The decoder does not recognise text: it draws the received
signal as a picture (black writing on white, the last 8 rows) and you read it. Each column
is drawn twice above each other, so a complete character is always visible whatever the
timing.

- **Tuning**: the signal at about **980 Hz audio** (red line about 1 kHz below it).
- **Frequencies (dial, USB)**: 3.580, 7.077, 14.063 and 14.075 MHz (Feld Hell Club / fldigi
  lists).
- **View**: the picture instead of the audio spectrum, above the text area.
- **Status line**: the signal level above the noise in dB.

## FSQ

FSQ (Fast Simple QSO) is an HF chat mode: 33 tones 8.8 Hz apart, about 300 Hz wide, 2 to 6 baud.
Tune in USB so the signal sits around 1500 Hz audio (the usual FSQ centre); the decoder looks
+-175 Hz around it. Every speed (FSQ-2, -3, -4.5, -6) is recognised by itself, no setting needed.
Text is shown once per transmission, starting with the sender's callsign: `n0call: allcall hello`.
"CRC ok" means a directed FSQCall header whose checksum matches. Noise never prints text: a
transmission is only shown after a valid `callsign:` header. The table lists the stations heard.
Receive only: FSQCall's automatic replies (?, &, ^ ...) are not sent.

## Settings

In the side panel, page **Settings**:

- **RTTY reverse (mark/space)**: off (default) = mark is the higher tone; on = swapped, for
  stations that send the other way round. Applies to all three RTTY decoders.

Only in the settings database (pluto_radio.db in the settings folder, table decoder_param or setting; no control in the program):

- **digi_center**: the audio centre of the PSK and RTTY decoders in Hz, 400-2600, default
  1000.
- **rtty_usos**: 0 turns unshift-on-space off, default on.
- **fsq_freq**: the audio centre FSQ listens around, in Hz, 300-2700, default 1500.

Olivia, Contestia, MFSK, DominoEX, THOR, MT63 and Hellschreiber have no settings. A change on the
**Settings** page takes effect at once (the decoder is started again).

## Limits

- Receive only: these modes cannot be sent from the program.
- One station at a time: the decoder follows the strongest signal near its audio
  frequency. To read another station, move the red line.
- These decoders are own code (MT63: fldigi's code, built in), with no extra libraries, and are in
  every build, also the Windows build made with Visual Studio.
- FSQ: one signal around 1500 Hz at a time; a transmission whose `callsign:` header was missed is not shown.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
