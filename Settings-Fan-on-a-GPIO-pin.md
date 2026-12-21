Raspberry Pi only. A fan on the 5 V pins of the 40-pin header keeps running after **Switch off**
(MENU > power): the 5 V of the header comes straight from the power supply and stays on while the
computer is halted. With a small transistor between a GPIO pin and the fan, the computer switches the
fan itself: on above a temperature, off 10 °C lower, and off when it halts.

The section **Fan (switched by a GPIO pin)** is at the end of the settings tab **Controls**.

## Wiring

![The fan switched by an NPN transistor on GPIO14 (header pin 8).](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/fan.png)

*The fan switched by an NPN transistor on GPIO14 (header pin 8).*

- **Fan red (+)** to **+5 V**, header pin 4.
- **Fan black (-)** to the **collector (C)** of the NPN transistor.
- **Emitter (E)** to **GND**, header pin 6.
- **GPIO14** (header pin 8) through **1 kΩ** to the **base (B)**.
- **10 kΩ** from the base to GND: it keeps the fan off while the computer starts, before the pin is
  set up.
- **Diode** (1N4148 or 1N4001) across the fan, the **stripe (cathode) to +5 V**: it takes the voltage
  spike of the motor when it is switched off. The wrong way round it shorts the 5 V.
- A 3-wire fan: the yellow wire (speed signal) is not used.

Pins 4, 6 and 8 are next to each other on the edge row of the header, so one 3-pin plug fits. Pin 1 is
at the end away from the USB ports; the even pins (2, 4, 6 ...) are on the edge of the board.

Parts: an NPN transistor of at least 500 mA (BC337, 2N2222A), resistors of 1 kΩ and 10 kΩ, a diode
1N4148 or 1N4001. A 5 V fan of at most 300 mA (the usual 30-40 mm Pi fans take 80-200 mA).

**Mind the legs:** the BC337 is C-B-E (flat side towards you, legs down), the plastic PN2222A is
E-B-C. Other makes differ: check the datasheet.

**Never** connect the fan straight to a GPIO pin: the pins give 3.3 V and a few mA, and a motor on it
can break the Raspberry Pi.

## Settings

- **Pin of the transistor**: the GPIO (BCM number) with the header pin next to it. GPIO14 (pin 8) is
  the obvious one: next to 5 V and GND. GPIO14 is also the transmit line of the serial console: when
  that is on (`enable_uart=1` in the boot configuration) choose another pin, for example GPIO18 (pin 12).
  A pin of the GPIO tuning knob (tab Controls) is refused.
- **Switch on above**: 45 to 80 °C (60 °C at first). The fan stops again 10 °C lower.
- **Write**: writes the fan into the boot configuration (`/boot/firmware/config.txt`, its own marked
  block; the first change keeps a copy `config.txt.bak-pluto-knob`). It works after a **restart of
  the computer** (MENU > power > Restart).
- **Remove**: takes the block out again (after a restart the pin is no longer used).

The line below shows the CPU temperature now, the fan in the boot configuration and whether it runs
(**Not active yet** = written but the computer has not been restarted).

The program writes `dtoverlay=gpio-fan,gpiopin=14,temp=60000,hyst=10000`: the kernel's own fan driver
does the switching, also while this program is not running.

## Raspberry Pi 5

The Raspberry Pi 5 has its own 4-pin fan connector (FAN, for the Active Cooler): a fan there is
switched and speed-controlled by the Pi itself and stops at switch-off. It needs nothing here. A fan on
the 5 V pins of a Pi 5 header keeps running just like on a Pi 4: use the same circuit.

## Less power when switched off

Even with the fan off, a halted Pi 4 still takes some power. The EEPROM settings
`POWER_OFF_ON_HALT=1` and `WAKE_ON_GPIO=0` (`sudo rpi-eeprom-config --edit`) switch more of it off,
but then only unplugging the power starts it again; the 5 V pins of the header stay powered either
way. This program does not change the EEPROM.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
