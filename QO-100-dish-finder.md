Helps to point a dish at QO-100 and to turn the LNB right. Open it in **QO-100 DATV**, receive
view, side panel **Settings > Channel > Dish finder...**. While it is open the radio measures the
beacon instead of receiving DATV; **Back** (the last key at the bottom) goes back to DATV, which
starts again on its own channel. It never transmits, and it cannot be opened while you transmit.

The position comes from **Settings > Station** (GPS, or the position / locator you typed). The top
bar shows the tabs **1 Point**, **2 Peak** and **3 LNB skew**, the title and the position in use
("Position: GPS · JO20 · 50.85 N 4.35 E"); without a position it says "No position: set it in
Settings > Station" and the numbers stay empty. The GPS position is read again every few seconds.

The keys at the bottom (all remembered, as is the tab):

- **BEACON**: which beacon is measured (see [2 Peak](QO-100-dish-finder#2-peak)).
- **SPEED**: **fast** or **slow**.
- **TONE**: **on** or **off**.
- **DISH**: the offset angle of the dish (window "Offset angle of the dish (0 = no offset)", 0 to
  40°); the key shows **offset 22°** or **no offset**.
- **DECLINATION**: the magnetic declination of your place (window "Magnetic declination (+ =
  east)", -60 to +60°).
- **Back**: back to DATV.

## 1 Point

What to set the dish to, worked out for your position (QO-100 is at 25.9° E, 35 786 km above the
equator):

- **Azimuth (true north)**: the direction, in degrees from true north, clockwise (orange in the
  compass). Under it the value for a magnetic **compass** (blue): the azimuth minus the **declination** of your
  place. Set the declination with the key **DECLINATION** (+ = east; look it up for your place,
  e.g. with NOAA's magnetic field calculator; in western Europe it is a few degrees). A compass
  close to the dish's metal or a car shows wrong.
- **Elevation**: how far above the horizon the dish must look (the orange arc). For an **offset
  dish** the face of the dish points lower: set the offset angle of your dish with **DISH** (often
  20 to 28°; 0 = a dish without offset) and the line under it gives the angle of the face. Below
  the horizon it says "QO-100 cannot be seen from here".
- **LNB skew**: how far to turn the LNB (see tab 3).
- **Distance** to the satellite and the delay of a signal up and down.

### On the screen: Dish finder, tab 1 Point (JO20AB)

![On the screen: Dish finder, tab 1 Point (JO20AB)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_finder_point.png)

| No. | What | What it does |
|---|---|---|
| **1** | Tabs | 1 Point, 2 Peak, 3 LNB skew: the three steps of aiming a dish. |
| **2** | Position | Where the numbers are worked out from: the station position (GPS or manual, settings > Station). |
| **3** | Compass | Orange needle = the direction to QO-100 from true north; blue needle = what a compass shows (with the declination). |
| **4** | Elevation | How high above the horizon the satellite stands. |
| **5** | Numbers | Azimuth, elevation (with the angle of an offset dish), LNB skew and distance. |
| **6** | Keys | BEACON: which beacon is measured; SPEED: fast or slow meter; TONE: a tone that rises with the signal; DISH: the offset angle of the dish; DECLINATION: magnetic declination for the compass. |
| **7** | Back | Back to the DATV receiver. |

## 2 Peak

Fine pointing on a beacon. The line above it names the beacon and its frequency. The large number
is how far the beacon stands above the noise, in dB (green = found, from about 7 dB; orange = not
yet, "No beacon found yet: point the dish (tab 1) and turn it slowly."); next to it the **best**
value since the screen opened and how far you are from it ("-1.5 dB from the best"). The bar (0 to
30 dB) shows it too, the white mark is the best value (**Reset best** starts again). The graph shows the last 60 seconds: turn the dish
a little, wait a second, and watch the line; go back to where it was highest. The strip at the top
right is the spectrum around the beacon.

- **BEACON**: **NB CW** (lower CW beacon 10489.500 MHz, the default), **NB PSK** (middle beacon
  10489.750), **NB CW high** (upper beacon 10490.000) or **WB DATV** (the wideband DATV beacon at
  10491.500; its level compared with the gap between the transponders). For the narrowband beacons
  the line at the bottom right says how far from its place the beacon was found: the error of the
  LNB left after the correction of the QO-100 profile.
- **SPEED**: **fast** follows the dish at once, **slow** gives a calmer number.
- **TONE** (or the button **Tone: on** / **Tone: off**): a tone on the speaker whose pitch rises
  with the signal (300 Hz at the noise, 50 Hz higher per dB, at most 1800 Hz), so you can point the
  dish without looking at the screen. Its loudness is the speaker volume (tile at the top left of
  the DATV screen).

The frequencies are sky frequencies: the transverter / LNB profile of QO-100 converts them, as in
the rest of the program. A big LNB error (more than 150 kHz) is not searched: first correct the
LNB frequency in Settings > Transverter.

### On the screen: Dish finder, tab 2 Peak

![On the screen: Dish finder, tab 2 Peak](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_finder_peak.png)

| No. | What | What it does |
|---|---|---|
| **1** | Signal | How far the beacon is above the noise, the best value so far and how far you are from it. |
| **2** | Last 60 s | The signal over the last minute: turn the dish slowly and wait for the line. |
| **3** | Spectrum | The spectrum around the beacon: the beacon is the peak in the middle. |
| **4** | Tone | A tone that goes higher with a stronger signal: aim without looking at the screen. |
| **5** | Reset best | Forget the best value, for example after moving the dish a lot. |

## 3 LNB skew

The satellite's polarisation does not look upright from your place: the LNB has to be turned by
the **skew** angle. The drawing shows it seen from **behind the dish, looking towards the
satellite**: turn the LNB from upright by the angle shown, clockwise or counter-clockwise as the
text says (in Belgium and the Netherlands about 15-20° counter-clockwise). Then turn it a few
degrees each way and keep the position with the best signal (the same meter as in tab 2).

The narrowband transponder sends with vertical, the wideband (DATV) transponder with horizontal
polarisation; an LNB with both chooses with its supply voltage. The skew is the same for both: for
the wideband transponder the LNB is turned a quarter turn further.

- [Back to DATV](DATV)

### On the screen: Dish finder, tab 3 LNB skew

![On the screen: Dish finder, tab 3 LNB skew](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_finder_skew.png)

| No. | What | What it does |
|---|---|---|
| **1** | LNB | How far to turn the LNB, seen from behind the dish towards the satellite. |
| **2** | Fine-tune | Turn the LNB a few degrees each way and keep the position with the best signal. |

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
