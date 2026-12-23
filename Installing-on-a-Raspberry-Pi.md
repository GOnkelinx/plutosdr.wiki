How to put Pluto Radio on a Raspberry Pi for the first time. Later versions come through
Settings - tab **Update**.

## What you need

- A Raspberry Pi 4 with the 800x480 touch screen.
- An SD card of 8 GB or more (16 GB is roomier) and a PC with a card reader.
- Internet on the Raspberry Pi: a network cable or Wi-Fi.

## 1. Make the SD card

### Start Raspberry Pi Imager

Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your PC, put the SD card in the
card reader and start the program. NEXT takes you to the next screen each time.

### Device

Choose **Raspberry Pi 4**.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/1-device.png" alt="Imager: Raspberry Pi 4 selected" width="480">

### Operating system

Choose **Raspberry Pi OS (other)**.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/2-os-other.png" alt="Imager: Raspberry Pi OS (other) selected" width="480">

### The right version

Choose **Raspberry Pi OS Lite (64-bit)**, at the top of this list. The text below it says "Debian
**Trixie** with **no desktop environment**". A "Legacy" or a 32-bit version does not work.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/3-os-lite.png" alt="Imager: Raspberry Pi OS Lite (64-bit) selected" width="480">

### Storage

Choose your SD card (8 GB or more). **Everything on it is erased**, so check that it is the right one.

### Hostname

The name of the Raspberry Pi on your network, for example `sdrpluto`. You need it later to log in.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/4-hostname.png" alt="Imager: hostname sdrpluto" width="480">

### Localisation

Choose the capital of your country. The time zone and the keyboard layout follow from it.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/5-localisation.png" alt="Imager: Brussels, Europe/Brussels, keyboard be" width="480">

### User

Choose a user name, for example `pi`, and a password of your own. Remember both: you need them to log in
and to install.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/6-user.png" alt="Imager: user name and password" width="480">

### Wi-Fi

Fill in the name (SSID) and the password of your Wi-Fi network. With a network cable you can leave this
empty.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/7-wifi.png" alt="Imager: Wi-Fi name and password" width="480">

### Remote access (SSH)

Switch **SSH** on and choose to log in with a password. You can then install from your PC, without a
keyboard on the Raspberry Pi.

<img src="https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/8-ssh.png" alt="Imager: SSH on, with password" width="480">

### Write

Raspberry Pi Connect is not needed: leave it off. Write the card, put it in the Raspberry Pi and switch it
on. The first start takes a few minutes.

## 2. Install the program

Log in from your PC: open PowerShell (Windows) or a terminal (Mac, Linux) and type this, with your own user
name and hostname. The first time, answer `yes`. The password stays invisible while you type it.

```sh
ssh pi@sdrpluto.local
```

Or log in with a keyboard on the Raspberry Pi. Then type:

```sh
curl -fsSL https://gonkelinx.github.io/plutosdr/install.sh | sudo bash
```

Everything the program needs is installed too. It then starts by itself, also at every power-on.

## 3. Updates

The program looks for new versions itself: Settings, tab Update. It installs nothing without your
confirmation, and keeps your settings.

## 4. First settings

- Connect the receiver to a USB port and choose it on the main screen.
- In Settings - tab **Station** fill in the language, your callsign and your locator.
- Transmitting is off until you allow it in the tab **Transmit**.

## If it does not work

- **"This system is ..."** or **"A 64-bit system is needed"**: the card has another system. Make it
  again with the choice of step 1.
- **"Run this with sudo"**: type the command again with **sudo** in it, as shown above.
- **"No answer from ..."** or **"No signature on ..."**: check the address and the internet connection.
- **"The server sent something unreadable"**: try again later.
- **"Less than 900 MB free"**: use a larger SD card.
- **"The signature is wrong"** or **"The download is damaged"**: nothing was installed. Try again,
  and tell the maker if it keeps happening.
- **"Version ... is installed and newer than ... on the server"**: nothing was changed; an older
  version is never installed over a newer one.
- You can always run the command again. It repairs the installation and keeps your settings.

- [Update: new versions](Settings-Update)
- [Station: language, callsign, location](Settings-Station)
- [Connections](Connections)

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
