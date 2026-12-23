A tap on the clock (radio view, decoder view, DATV, DAB+ radio or the measuring instruments) opens the world map.
The radio keeps running underneath. **Close** at the top right goes back to where you were.

## On the screen: The world clock

![On the screen: The world clock](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_world.png)

| No. | What | What it does |
|---|---|---|
| **1** | Countries | Choose the countries and time zones to show, and switch the solar data on or off. |
| **2** | Close | Back to the radio. |
| **3** | Map | Tap a country to show its time. Drag sideways to turn the globe. |
| **4** | Solar data | Solar flux, sunspots and the magnetic field: what to expect on HF. |
| **5** | Chosen countries | Their time and date. Blue = another date than here. |
| **6** | Sunrise and sunset | Needs your locator: Settings > Station. |

## The screen

- **Top bar**: your own time (large), the weekday and date with "local time" (or UTC when the
  clocks show UTC, see [Station](Settings-Station)), **Countries**, **?** and **Close**. A tap on
  the map shows a short message there for a few seconds (the country and its time, "removed", or
  "No country here").
- **Hour strip** above the map, the map in the middle.
- **Bottom row**: at the left the solar data, in the middle a card per chosen country (name, local
  time, weekday, difference with UTC; slide sideways when there are many), at the right sunrise and
  sunset at your station.
- The first time the map shows your own country (from your locator), New York, Tokyo and Sydney.

## The map

- **Day and night**: the dark part is where the sun is down now; the soft edge is the twilight
  (the grey line, interesting for HF). The lights are cities. The yellow disc is where the sun is
  straight overhead.
- **Red house**: your station, from the locator in [Station](Settings-Station).
- **Tap a country**: it is ticked and turns orange, and its local time appears on the map (a yellow
  dot with the city and its time) and as a card in the bottom row. Tap again to remove it. A tap
  just beside a small island still finds it; a tap in the sea says "No country here".
- **Drag sideways**: turns the globe. The position is remembered.
- **Numbers above the map**: the theoretical hour zones of 15 degrees (the hour there now), with
  their difference from UTC below (-11 to +12). Countries often use another time: the ticked countries show the official one.

## Countries and time zones

**Countries** opens the list over the whole screen, with **Close** at the top right. The keys
**Chosen** (the countries you ticked) and **A** to **Z** (the countries with that first letter, by
their name in the language of the program) choose what the list shows; every line has the local
time in front. Tick as many as you like; the map follows at once. A
country with several time zones (United States, Russia, Australia, Brazil ...) has one line per
zone, named after its main city; on the map you tap the zone itself.

The times follow the official IANA time zone database, with summer time and half hours (India,
Nepal). "summer" behind the time means that summer time is in force there. A blue time: another
date than here. The rules are part of the program: when a country changes its time, an update of
the program is needed.

### On the screen: Countries (world clock > Countries)

![On the screen: Countries (world clock > Countries)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_pop_countries.png)

| No. | What | What it does |
|---|---|---|
| **1** | Solar data | On: the solar indices are fetched from NOAA over the internet. |
| **2** | Letters | Chosen = the countries on the clock; a letter = all countries with that letter. |
| **3** | Countries | Tick a country (or a city of a large one) to show its clock. |

## Sun and propagation

- **Sunrise** and **Sunset** at your station, in your own local time, with "sunrise in h:mm" or
  "sunset in h:mm" and your locator below. Near the poles: **Midnight sun** or **Polar night**.
  Without a locator: "set your locator (Station)".
- **Solar flux**: radio flux at 10.7 cm. Higher (above about 120) = better high HF bands.
- **Sunspots**: the sunspot number; **Spot area**: their total area (millionths of the visible
  half of the sun).
- **A** and **K**: unrest of the earth's magnetic field. K of 4 or more = disturbed HF.
- **Dst**: the ring current in nT. Far below zero (-50 and lower) = a magnetic storm.

The solar data panel shows "loading..." until the data is there, "no internet" when it cannot be
fetched, and "off" when it is switched off. The solar data comes from NOAA (USA) over the internet, at most once every half hour and only
while this screen is open. Nothing about you is sent. Switch it off in **Countries** with
**Solar data from the internet (NOAA)**. Flux and sunspots are yesterday's values: NOAA
publishes them once a day.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
