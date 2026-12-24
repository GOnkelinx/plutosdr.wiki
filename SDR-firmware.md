Settings (gear) - tab **Update**, part **SDR firmware**: the radios that are connected, the firmware they run, and
newer firmware. The program writes firmware only when you ask for it, after a question that names the
radio and the firmware. Writing is refused while you transmit, and the radio is closed first: nothing
can transmit while it writes.

## The radios

One line per radio found at the start (or after **Search** in the radio list). The firmware version is
only known for the radio the program uses now: choose another radio first to read its version.

- **Update available**: a newer version of the same maker was found at the last check.
- **Other firmware possible**: an ADALM-Pluto can also run firmware of another maker.
- **Up to date**: the newest version runs.
- **LimeUtil checks it**: a LimeSDR's firmware and gateware come with LimeSuite.
- **Update...** (green, when the same maker has a newer version) / **Firmware...** / **Details**: the window of that radio (below).

## Checking

- **Check for updates** (top of the Update tab): asks GitHub for the newest release of Analog Devices (plutosdr-fw), F5OEO
  (plutosdr-fw), Great Scott Gadgets (hackrf) and Lime Microsystems (LimeSuite). Below the button:
  when that was and what was found.
- The program also looks by itself, as often as **How often to check** in the tab Update says (not in
  the first two minutes after the start). It only reads; it never installs.

The program sends nothing about you or your radio; GitHub only sees that this computer asks.

## ADALM-Pluto

On the left the choices, on the right what each one means:

- **Analog Devices (installed now)**: the same version again, useful when the radio misbehaves. Only shown when an
  older version of Analog Devices runs (otherwise it is the same as the newest one below it).
- **Analog Devices, newest**: the official firmware, 70 - 6000 MHz.
- **F5OEO PlutoDVB2**: firmware of another maker. Receiver and transmitter go down to 46.875 MHz (6 m),
  and it has a DVB-S2 modulator in the Pluto itself. Below 70 MHz the chip works outside its
  specification: strong harmonics. **Transmit only through a low-pass filter.** Going back to Analog
  Devices is always possible.
- **File from a USB stick**: a pluto.frm you downloaded yourself, in the top folder of the stick or in a
  folder "pluto". The program only checks that it is a Pluto firmware file; it cannot tell whether it is
  complete or genuine.
- The firmware that runs in the Pluto now is **green** with the chip **Installed**; the one you chose has a
  blue frame. When the window opens the firmware that runs now is chosen if it is F5OEO, else the newest of
  Analog Devices. The title shows the maker and version too (also in Settings > About).
- On the right, under **What changes**: a short summary. The key **Release notes of the maker...** beside it
  opens the maker's own release notes from GitHub over the whole screen in large letters, untranslated, as on
  the release page (**Back** closes them).
- **All versions (also older ones)**: tick it to list the older releases of Analog Devices and F5OEO
  as well (read from GitHub, the last 30 of each, newest first). Only to go back to a version that
  worked when a newer one misbehaves. Untick it to see the newest versions only.

The download is checked with the SHA-256 that GitHub publishes for the file (when there is one), and the
file must be a firmware file of the Pluto. Before the update the program keeps a copy of the firmware
that is on the Pluto now (only Analog Devices' versions can be fetched again) for the recovery.

**Install...** asks the question below and then writes the firmware you chose. **Recovery...** opens the
recovery window (below). **Pluto settings...** opens the window below.

**Keep the Pluto's settings** (unticked every time the window opens: an update normally brings back the
maker's own settings; tick it only to keep yours): before the update the program reads the settings
inside the Pluto (its U-Boot environment) and afterwards puts the ticked groups back where they
changed; the Pluto then restarts once more. After a recovery over DFU it uses the copy read last.

### On the screen: Firmware of the ADALM-Pluto (example)

![On the screen: Firmware of the ADALM-Pluto (example)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_fw_pluto.png)

| No. | What | What it does |
|---|---|---|
| **1** | Back | Back to the Update tab. |
| **2** | Versions | Tick All versions for older ones too. The installed one is marked; a file from a USB stick is possible too. |
| **3** | Details | Source, frequency range, file, how it is written and what is kept. |
| **4** | What changes | The maker's release notes. |
| **5** | Keep the Pluto's settings | Keep the settings inside the Pluto (crystal correction, mode, address). |
| **6** | Install... | Asks first, then writes the firmware. |
| **7** | Pluto settings... | The settings inside the Pluto (U-Boot environment). |
| **8** | Recovery... | When the Pluto does not come back. |

## Settings inside the Pluto

The Pluto keeps some settings in its own flash (`fw_printenv` / `fw_setenv` on the Pluto). A recovery
over DFU can lose them, for example the AD9364 mode: the Pluto then works as an AD9363 and receives
only 325 MHz - 3.8 GHz (no 2 m, no 70 cm below 325 MHz).

Each group shows its value **in the Pluto** now and in the **copy** this program keeps. Tick the groups
that must be kept during an update and put back with **Put back**:

- **AD9364 mode**: `compatible=ad9364` (and `attr_name=compatible`, `attr_val=ad9364`): 70 MHz - 6 GHz.
  The board name `model` ("Analog Devices PlutoSDR Rev.C (Z7010/AD9363)") names the chip too and follows
  the mode you choose; it is never removed. F5OEO's firmware reports this name as it is, ADI's firmware
  corrects it itself. When the name and the mode disagree, reading proposes the right name: **Write
  changes** writes it. The chip on a Rev.C Pluto is an AD9363; AD9364 is the mode it runs in.
- **Crystal correction**: the measured frequency of the 40 MHz crystal (`ad936x_ext_refclk`, set
  through `xo_correction` in the Pluto's config.txt).
- **Processor cores** (`maxcpus`), **Receivers and transmitters** (`mode`, 1r1t or 2r2t on Rev.C/D),
  **Reference clock** (internal or external, Rev.C/D).
- **USB network**: the Pluto's address on the USB cable (192.168.2.1), this computer's, the kind of USB
  network and the name. **Ethernet and Wi-Fi adapter**: address, mask, gateway, Wi-Fi name and password
  (never shown or logged). **USB suspend**.

Buttons: **Read** reads the Pluto again. **Keep as copy** makes what was read the copy (the copy is also
read before every update; a Pluto that lost its settings never replaces it by itself). **Put back** writes
the ticked groups of the copy that differ and restarts the Pluto (about 30 s; the radio comes back by
itself).

To change a value, use the field at the right of its group: AD9363 or AD9364, the crystal frequency
(**Change...**, between 39.9 and 40.1 MHz), 1 or 2 processor cores, 1r1t or 2r2t, internal or external
reference clock, USB suspend 0 or 1. The line then shows **New:**. **Write changes** writes the changed
groups and restarts the Pluto. The network groups can only be read here (a wrong address would cut the
connection): change them in the Pluto's config.txt. Nothing is written while transmitting.

The program reaches the Pluto over its USB network with ssh (user root, the Pluto's default password
"analog"). Only on the Raspberry Pi.

## Writing

The question names the radio and the firmware. **Yes, write** starts; **Cancel** changes nothing.
Do not unplug the radio or switch off the power until it is back.

## Progress

The steps: download, check the file, close the radio, write, wait for the radio to come back, check the
version and, when **Keep the Pluto's settings** is ticked, a seventh step: put back the Pluto's settings
(the Pluto restarts once more for them).

An ADALM-Pluto gets its firmware on its own USB disk; when that disk is ejected it checks the file and
writes its flash itself: the blue LED blinks fast for about 4 minutes, then it starts again. The note at
the bottom says so while it works; under the bar on the right the window counts down to its time-out. The program finds it again by itself and shows the version and
frequency range it reports.

- **Back in recovery mode**: a Pluto that comes up in DFU mode while the program waits has a firmware that
  does not start. The window says so at once and offers **Recovery...**.
- **Not back**: after a while the note asks you to unplug the Pluto, wait 5 seconds and plug it in again
  (only when its LED no longer blinks fast). The program goes on by itself when it is back. After about 10
  minutes the window gives up and offers the recovery.
- **Cancel** works only during the download: nothing was written yet. After that the program waits until
  the radio is back; it never stops halfway.

## Recovery

1. **Unplug and plug in again**, wait 30 s. **Search again** looks for the radio at once.
2. **Put the previous firmware back**: the copy kept before the update.
3. **Recovery mode (DFU)**, the last resort. The Pluto's boot loader stays intact, so it can always be
   written again: unplug the Pluto, hold the small button next to the USB socket (a paper clip), plug in
   the USB cable and keep holding 3 s. The LED stays on: DFU mode. **Write via DFU...** then writes Analog
   Devices' pluto.dfu with dfu-util (about 2 minutes). The settings in the Pluto may be lost; the
   settings of this program are not.

On the Raspberry Pi this needs the package dfu-util (`sudo apt-get install dfu-util`); on Windows
dfu-util.exe on the PATH. Still nothing? Export the service log (Settings > Service) and ask for help.
**Help page** opens this page; **Close** closes the recovery window.

### On the screen: The Pluto did not come back after an update

![On the screen: The Pluto did not come back after an update](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_fw_recovery.png)

| No. | What | What it does |
|---|---|---|
| **1** | 1 Unplug | Unplug, plug in again and search. |
| **2** | 2 Previous firmware | Write the version that was installed before. |
| **3** | 3 Recovery mode (DFU) | The last resort: the boot loader always stays intact. |

## HackRF One

Shows the firmware that runs and the newest release. **Update to ...** downloads the release, takes
hackrf_one_usb.bin from it and writes it with hackrf_spiflash, then resets the HackRF (about 30 s). The
firmware should match the libhackrf of this computer. If writing fails: hold the DFU button, press RESET,
and write it again. Needs the package hackrf (`sudo apt-get install hackrf`) or hackrf_spiflash.exe on
the PATH.

## LimeSDR

Shows the firmware and gateware (FPGA). **Update with LimeUtil...** runs `LimeUtil --update`: LimeSuite
carries the versions that belong to it and writes only what differs (about 1 minute). Needs LimeUtil
(package limesuite).

LimeUtil also knows the **LimeSDR Mini 2.0**. A LimeSDR that only LimeSuiteNG finds (the spare driver, listed with
"limesuiteng") says "This program cannot update this radio": update it with LimeSuiteNG's own tools.

## RTL-SDR

An RTL-SDR has no firmware: everything is fixed in the chip. The window shows its USB data (EEPROM):
maker, product, serial number, tuner and the kind the program recognised (generic dongle, RTL-SDR Blog V3
or V4). Only that EEPROM could be written (rtl_eeprom), and a wrong write can make the dongle
unrecognisable, so this program only shows it.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
