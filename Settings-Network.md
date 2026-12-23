The network of the Raspberry Pi: the address of the network cable (eth0) and Wi-Fi (wlan0),
Wi-Fi networks and the network time. On a PC this tab only shows "Not available on this
computer": the PC's own network is not changed by this program. The settings are read from
the system when the tab opens and every few seconds while it is open.

## On the screen: Tab Network (grey on a PC; it works on the Raspberry Pi)

![On the screen: Tab Network (grey on a PC; it works on the Raspberry Pi)](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/mark_set_network.png)

| No. | What | What it does |
|---|---|---|
| **1** | Interface | Network cable or Wi-Fi. |
| **2** | Address | Automatic (DHCP) is usually right. |
| **3** | Fixed address | Only when Address is set to fixed. |

## State and address

- **State**: per interface the connection, the address (fixed or DHCP), gateway, DNS and MAC.
- **Interface**: eth0 (network cable) or wlan0 (Wi-Fi); the form below shows its settings.
- **Address**: **Automatic (DHCP)** or **Fixed address**. With a fixed address fill in **IP
  address**, **Netmask** (255.255.255.0 or 24), **Gateway (router)** (empty = none) and
  **DNS server 1** / **2**.
- **Apply**: asks for confirmation first, then applies (this can take half a minute).

## Confirm a change

A change of the address, a Wi-Fi connection and switching Wi-Fi off can cut the connection to
the Pi (SSH, VNC, the Pluto over the network). After the warning (**Apply** / **Connect** /
**Switch off**, or **Cancel**) the change is made and a question stays on the screen: tap
**Keep** when everything still works. Without an answer the previous setting comes back by
itself after 90 s (also after a restart of the program); **Undo** restores it at once.

## Wi-Fi

- **Wi-Fi on**: the Wi-Fi radio of the Pi. Switching off asks for confirmation (see above).
- **Country (allowed channels, 5 GHz)**: the Wi-Fi country; fully active after a restart of
  the Pi.
- **Networks in range**: **Scan** looks for networks; tap one to take its name. Each line
  shows the signal strength, channel, band, security and (saved).
- **Network name (SSID)**, **Password** (the eye shows it; empty = open network or the saved
  password) and **Hidden network**, then **Connect**.
- **Saved Wi-Fi networks**: arrows down / up change the priority (higher is chosen first when
  several are in range), **Auto on/off** = connect automatically or not, **Forget** deletes
  the network (not the one in use). WPA-Enterprise (802.1X) and WEP networks can only be used
  when they were already saved on the Pi.

## Network time (NTP)

- The state line shows whether the clock is synchronised, the server, the last offset and the
  servers configured.
- **Time from the internet (NTP)**: on/off.
- **NTP servers (max. 4)**: names or IP addresses separated by spaces or commas; empty = system default.
  **Examples**: the buttons **be.pool.ntp.org**, **pool.ntp.org** and **Default** (empty = the system's
  own servers) fill in the field. **Apply** sets it; the line below says **Done.** or what failed.
- A server in the local network works too. The time zone is set in tab Station. The frequency
  calibration (Station) measures against this clock: wait until it is synchronised.

---
[Contents](Home) | [Troubleshooting](Troubleshooting)
