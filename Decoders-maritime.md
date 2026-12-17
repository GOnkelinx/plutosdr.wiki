Part of the [digital modes overview](Digital-modes). List group **Maritime**.

Coast-station broadcasts and calls of the maritime safety system (GMDSS). On MF/HF the
dial is put 1 kHz below the assigned frequency in USB, so the signal lands on 1000 Hz audio:
the frequencies in the **FREQUENCY** list already are. The decoders come from x6100_gui (the
VHF DSC demodulator is own code); they are in every build. Receive only.

## On the screen: NAVTEX

![On the screen: NAVTEX](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_dec_navtex.png)

| No. | What | What it does |
|---|---|---|
| **1** | Status | Whether a signal was found. |
| **2** | FREQUENCY | 518 kHz, 490 kHz and the others. |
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

## Settings

NAVTEX and DSC have no settings. Noise blanker and noise reduction are off while a decoder
runs.

- [Back to the overview](Digital-modes)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
