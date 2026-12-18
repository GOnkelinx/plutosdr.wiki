

## On the screen: Tab Receive

![On the screen: Tab Receive](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_rx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bandwidth | How much spectrum is shown. |
| **2** | Look | Line, white or colour. |
| **3** | Band plan | The coloured strip under the waterfall, on or off. |
| **4** | Read the file again | After you changed bandplan.txt. |
| **5** | Standard band plan | Back to the plan of the program; your own file is kept. |
| **6** | The file | Number of bands, wrong lines, and where the file is. |
| **7** | Automatic range | The colours follow the noise by themselves. Below it: the range by hand, noise blanker, noise reduction and notch. |

## Display

The squelch and the tone squelch (CTCSS) are on the main screen: tap **SQL**
([Squelch](Transceiver#squelch)).

- **Spectrum/waterfall bandwidth**: how much of the 2.048 MHz the SDR receives is shown:
  2 MHz (default), 1 MHz, 500, 250, 200, 100, 50, 25, 20, 10, 5 or 2 kHz.
- **Look of the spectrum and waterfall**: Line, White (default) or Colour; for the radio and the
  decoder view. The measuring instruments keep their own look.
- **Automatic waterfall range**: on (default) = the colours follow the noise floor.
- **Minimum (bottom, dB)** and **Maximum (top, dB)**: the colour range of the waterfall when
  the automatic range is off, -150 to 0 dB (defaults -110 and -40 dB). They always stay at
  least 10 dB apart.

## Band plan

**Band plan under the waterfall**: shows or hides the coloured strip (see
[Band plan](Transceiver#band-plan)). On by default.

The plan is a file of its own, **bandplan.txt**, in the folder with your settings; the full name is shown
here. You can change it with any text editor:

- PC: the folder `%APPDATA%\pluto_radio\pluto_radio`.
- Raspberry Pi: `~/.config/pluto_radio`.

Every line is one band: `from MHz; to MHz; kind; mode; tune MHz; English name; Dutch name`. For
example `145.775; 145.800; amateur; NFM; 145.7875; My repeater; Mijn relais`. The top of the file
explains it. A narrow line lies on top of a wider one, so you can add your own channels.

- **Read the file again**: after a change, without starting the program again. The text under the keys
  tells how many bands there are and which line could not be read.
- **Standard band plan**: the plan of the program again. A file you changed is kept as
  **bandplan.txt.old**.

An update never overwrites a file you changed; the newest standard plan is then put next to it
as **bandplan.default.txt**. The file is also part of the [service log](Settings-Update#service-log).

## Noise blanker, noise reduction, notch

The same functions as on the Xiegu X6100. They are off while a digital decoder runs.

- **Noise blanker (NB, against pulses)**: removes short pulses (ignition, electric fences).
  **NB threshold** 0-100 (default 10) and **NB width** 0-100 (default 10).
- **Noise reduction (NR)**: lowers the hiss between speech. **NR level** 0-60, default 30;
  more = quieter, but speech sounds more metallic.
- **Notch filter**: removes one tone. **Automatic notch (finds whistles)** looks for the
  strongest whistle itself; otherwise set **Notch frequency** (100-3000 Hz in 10 Hz steps,
  default 1000 Hz) and **Notch width** (10-100 Hz, default 50 Hz).

## Receiver LO beside the frequency

**Receiver LO beside the frequency (against hum)**: Off, 50, 100 (default) or 200 kHz. The receiver
of the radio does not tune exactly to your frequency but this much below it (or above it at the edge
of its range); the program shifts the channel back. You notice nothing of it: the red line and the
frequency stay the same. Why: a receiver like the Pluto's has a correction for its own DC offset in the
middle of its band. A signal exactly there, such as an FM repeater that only sends its CTCSS tone, got
a humming buzz from it. At the widest span (2 MHz) the picture then stays around the receiver, so the
red line stands a little beside the middle, and the small line of its own DC offset can be visible
there. **Off** = the way it was before version 0.1.13.

## S-meter calibration

**S-meter calibration**: -60 to +40 dB, default -10 dB. The S-meter uses S9 = -73 dBm below
30 MHz and -93 dBm above (6 dB per S-unit). Feed a known signal (signal generator) and shift
the calibration until the S-meter shows the right value.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
