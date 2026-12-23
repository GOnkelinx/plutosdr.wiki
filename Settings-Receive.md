

## On the screen: Tab Receive

![On the screen: Tab Receive](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_rx.png)

| No. | What | What it does |
|---|---|---|
| **1** | Bandwidth | How much spectrum is shown. |
| **2** | Look | Line, white or colour. |
| **3** | Band plan | The coloured strip under the waterfall, on or off. |
| **4** | Standard band plan | The plan of the program again; the plan you had is kept as text in bandplan.txt.old. |
| **5** | The plan | Number of bands and the database file it is kept in. |
| **6** | Automatic range | The colours follow the noise by themselves. Below it: the range by hand, noise blanker, noise reduction. |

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

The plan is kept in the database with your settings (**pluto_radio.db**; the full name is shown here).
Change it on the screen with **BAND > Band plans...** (see [Band plans](Transceiver#band-plans)), or export it as
CSV in **Settings > Backups**, change it on a PC and import it again. Every line is one band:
`from MHz; to MHz; category; mode; tune MHz; English name; Dutch name; favourite`, for example
`145.775; 145.800; amateur; NFM; 145.7875; My repeater; Mijn relais; yes`. A narrow band lies on top of a
wider one, so you can add your own channels. A **bandplan.txt** of an older version is taken over once, then removed.

- **Standard band plan**: the plan of the program again. The plan you had is kept as text in
  **bandplan.txt.old** in the settings folder. If that fails, the line says so and the plan stays
  as it was.
- The line next to it shows how many bands the plan has, whether it is **the standard plan** or
  **changed by you**, and the full name of the database. Lines of an imported plan that could not be
  read are counted there in orange, with the number of the first one.

An update renews only the bands and categories of the standard plan that you left as they were; bands
you changed or made yourself are always kept, and a standard band you deleted does not come back.
Ticking a favourite does not count as a change. The plan is also part of the
[service log](Service#service-log).

## Noise blanker, noise reduction, notch

The same functions as on the Xiegu X6100. They are off while a digital decoder runs.

- **Noise blanker (NB, against pulses)**: removes short pulses (ignition, electric fences).
  **NB threshold** 0-100 (default 10) and **NB width** 0-100 (default 10).
- **Noise reduction (NR)**: lowers the hiss between speech. **NR level** 0-60, default 30;
  more = quieter, but speech sounds more metallic.
- **Notch filter**: removes one tone. **Automatic notch (finds whistles)** looks for the
  strongest whistle itself; otherwise set **Notch frequency** (100-3000 Hz in 10 Hz steps,
  default 1000 Hz) and **Notch width** (10-100 Hz, default 50 Hz).

### On the screen: Tab Receive, further down: noise blanker, noise reduction, notch

![On the screen: Tab Receive, further down: noise blanker, noise reduction, notch](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_rx_low.png)

| No. | What | What it does |
|---|---|---|
| **1** | Noise blanker | Against pulses (ignition, electric fences): threshold and width. |
| **2** | Noise reduction | Against hiss; the level. |
| **3** | Notch | Removes a whistle: by hand (frequency, width) or automatic. |

## Receiver LO beside the frequency

**Receiver LO beside the frequency (against hum)**: Off, 50, 100 (default) or 200 kHz. The receiver
of the radio does not tune exactly to your frequency but this much below it (or above it at the edge
of its range); the program shifts the channel back. You notice nothing of it: the red line and the
frequency stay the same. Why: a receiver like the Pluto's has a correction for its own DC offset in the
middle of its band. A signal exactly there, such as an FM repeater that only sends its CTCSS tone, got
a humming buzz from it. At the widest span (2 MHz) the picture then stays around the receiver, so the
red line stands a little beside the middle, and the small line of its own DC offset can be visible
there. **Off** = the way it was before version 0.1.13.

## RTL-SDR: kind and HF

Only for an RTL-SDR; the other radios ignore these settings. An RTL-SDR only receives: the
**TRANSMIT** key then shows "no TX" and does not transmit.

**RTL-SDR kind**: **Detect automatically** (default), **Generic dongle**, **RTL-SDR Blog V3** or
**RTL-SDR Blog V4**. The program recognises the kind from the USB data of the stick. Copies and sticks
with rewritten data exist: if the line **RTL-SDR now** shows the wrong kind, choose it here.

- **Generic dongle**: 24 - 1766 MHz. Lower only after a change on the board (a wire to the Q or I
  input of the RTL2832U chip); then choose the input below.
- **RTL-SDR Blog V3**: from 0.1 MHz with direct sampling (default **Auto**).
- **RTL-SDR Blog V4**: from 0.5 MHz. It has a converter for HF built in; the driver switches it in
  below 28.8 MHz. No direct sampling needed, the gain control keeps working.

**RTL-SDR HF (direct sampling)**: **As the kind** (default: Auto on a V3, Off otherwise), **Off**,
**Auto (Q input below 24 MHz)**, **Q input, always** or **I input, always** (only 0.1 - 28.8 MHz then).
With direct sampling the chip samples the antenna itself, without the tuner:

- weaker than the tuner and easily overloaded by strong broadcast stations;
- the gain control does not work, the chip's own AGC sets the level (a message says so);
- between 14.4 and 28.8 MHz signals from 0 - 14.4 MHz appear mirrored: use a low-pass filter of 30 MHz;
- below about 0.5 MHz the input is weak (long wave needs a good antenna);
- Auto switches between the tuner and direct sampling at 24 / 26 MHz; that gives a short gap.

The antenna voltage (bias tee) of the V3 and V4 always stays off.

## S-meter calibration

**S-meter calibration**: -60 to +40 dB, default -10 dB. The S-meter uses S9 = -73 dBm below
30 MHz and -93 dBm above (6 dB per S-unit). Feed a known signal (signal generator) and shift
the calibration until the S-meter shows the right value.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
