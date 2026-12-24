Raspberry Pi with a touch screen whose backlight can be set (the official Raspberry Pi touch display). The rows are
in the settings tab **Station**, right under **Screen rotation**. On a PC it is not shown: the monitor is not the
program's.

- **Brightness**: 5 - 100 %. It changes at once and is set again at every start.
- **Dim when not touched**: after the chosen time without a touch, key, knob step or controller button, the screen
  goes down to the **Dimmed brightness**. It never dims while transmitting.
- **After**: 1 - 60 minutes without a touch.
- **Dimmed brightness**: **Off** (backlight out, the screen is dark) or 5 - 50 % (never brighter than **Brightness**).
  The touch screen keeps working when it is off, so a tap still wakes it.

A dimmed screen wakes up at the first tap: that tap only wakes it and presses nothing below it. A knob step or a
button of a controller that wakes it does nothing else either. When the program stops, the screen goes back to
**Brightness**.

The brightness is written to `/sys/class/backlight/...`, which the group `video` may change (the package puts the
user of the radio in that group). If the setting has no effect, the service log says
"backlight cannot be written".

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
