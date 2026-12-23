Settings (gear wheel) - tab **Keyboard**: the layout of a USB keyboard and of the keyboard on the screen.

**USB keyboard** (Raspberry Pi only): the layout of a USB keyboard, for instance Belgian AZERTY,
French, German or US. The choice is made in the operating system (`/etc/default/keyboard`), so a
keyboard types with it at once and also after a restart. Every layout of the system is in the list,
sorted by name. **Variant**: a variant of that layout (for instance without dead keys, Dvorak);
**Standard** is the usual one. The line **Variant** only appears when the layout has variants. After a
choice the status line says **USB keyboard:** with the new layout, or **Keyboard layout not changed:**
with the reason. On a PC this part is not shown: the layout of Windows is used.

**On-screen keyboard**: the layout of the keyboard that appears on the screen when you tap a text
field. **As the USB keyboard** (on the PC: **As this computer's keyboard**) follows the layout above;
or pick any other layout and variant. Layouts that do not write Latin letters (Russian, Greek, Arabic,
...) get an **EN** key: it switches to US letters and back, for callsigns and addresses. **abc** / **ABC**
switch between small and capital letters, **1#** to digits and signs. The on-screen keyboard follows a
change at once.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
