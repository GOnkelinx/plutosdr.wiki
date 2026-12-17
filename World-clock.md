A tap on the clock (radio view, decoder view or the measuring instruments) opens the world map.
The radio keeps running underneath.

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

## The map

- **Day and night**: the dark part is where the sun is down now; the soft edge is the twilight
  (the grey line, interesting for HF). The lights are cities. The yellow disc is where the sun is
  straight overhead.
- **Red house**: your station, from the locator in [Station](Settings-Station).
- **Tap a country**: it is ticked and turns orange, and its local time appears on the map and in
  the bottom row. Tap again to remove it.
- **Drag sideways**: turns the globe. The position is remembered.
- **Numbers above the map**: the theoretical hour zones of 15 degrees, with their difference
  from UTC below. Countries often use another time: the ticked countries show the official one.

## Countries and time zones

**Countries** shows the list: **Chosen**, or a first letter. Tick as many as you like. A
country with several time zones (United States, Russia, Australia, Brazil ...) has one line per
zone, named after its main city; on the map you tap the zone itself.

The times follow the official IANA time zone database, with summer time and half hours (India,
Nepal). "summer" behind the time means that summer time is in force there. A blue time: another
date than here. The rules are part of the program: when a country changes its time, an update of
the program is needed.

## Sun and propagation

- **Sunrise** and **Sunset** at your station, in your own local time.
- **Solar flux**: radio flux at 10.7 cm. Higher (above about 120) = better high HF bands.
- **Sunspots**: the sunspot number; **Spot area**: their total area (millionths of the visible
  half of the sun).
- **A** and **K**: unrest of the earth's magnetic field. K of 4 or more = disturbed HF.
- **Dst**: the ring current in nT. Far below zero (-50 and lower) = a magnetic storm.

The solar data comes from NOAA (USA) over the internet, at most once every half hour and only
while this screen is open. Nothing about you is sent. Switch it off in **Countries** with
**Solar data from the internet (NOAA)**. Flux and sunspots are yesterday's values: NOAA
publishes them once a day.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
