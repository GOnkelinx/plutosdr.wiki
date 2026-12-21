Find what you see in the list and work from top to bottom. The quickest first step is nearly always **MENU > Settings > Test > Test everything**: it checks the radio, the sound, the microphone and the rest, and says what to do.

![The tab Test](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/screen_set_test.png)

## Starting and screen

| What you see | What to do |
|---|---|
| The screen stays black | Wait a minute after switching on. Check the flat cable and the power of the touch screen. Switch the Raspberry Pi off and on once. |
| A login prompt instead of the program | Log in and type `systemctl status pluto-radio`. Not found: [install it](Installing-on-a-Raspberry-Pi) again, your settings are kept. Found but stopped: `sudo systemctl restart pluto-radio`. |
| The program restarts by itself | It restarts after an error. Export the [service log](Service#service-log) and report it. Also check the power supply: see below. |
| Touching does nothing | Restart the Raspberry Pi. Then use **Try** in the tab Test: all nine circles must react. A USB mouse works as well. |
| A lightning sign, or USB devices that drop out | The power supply is too weak. Use the official one. The line **Power supply** in the tab Test shows it. |

## The radio

| What you see | What to do |
|---|---|
| Station box says **Demo** | No radio is in use. Tap that box, then **Search again**, and choose your radio. |
| The radio is not in the list | Use another USB cable (some only charge) and another port, without a hub. Wait half a minute after plugging in: an ADALM-Pluto starts slowly. Then **Search again**. If that fails, restart the Raspberry Pi. |
| The box says **no radio** | The radio was pulled out or lost its power. Plug it in again: it starts by itself (a Pluto needs half a minute). |
| The box says **stopped** | Tap it, then **Start**. |
| Only noise, no signals | Is the antenna on **RX** and not on TX? Is **PRE-GAIN** above 0 dB? Is the frequency in range: an ADALM-Pluto starts at 70 MHz, an RTL-SDR at 24 MHz. |
| A frequency is grey | Your radio cannot reach it. For HF with a Pluto you need an upconverter: [Transverter](Settings-Transverter). |
| Signals everywhere that should not be there | Too much signal. Lower **PRE-GAIN**. |
| Stations are a little off frequency | Normal for a cheap crystal. Correct it in [Station](Settings-Station). |
| The coloured band plan strip is gone | Switch it on in [Receive](Settings-Receive#band-plan). |
| The band plan does not fit my country | It is the European one. Change it in BAND > Band plans, or import your own as CSV: [how](Settings-Receive#band-plan). |
| My change in the band plan does not show | Tap **Read the file again**; the text under it tells which line is wrong. |
| The picture stands still | **HOLD** is on (red): tap it. |
| The sound stutters, test line **speed** is red | The connection is too slow. Use another port or cable, without a hub. |

## Sound

| What you see | What to do |
|---|---|
| No sound at all | 1. Is **VOLUME** above 0, and not "off"? 2. Is **MODE** something other than **Off**? 3. Is **SQL** off? 4. Tap **VOLUME > Audio output** and choose your headset. 5. **Play a tone** in the tab Test. |
| Another headset than before stays silent | Version 0.1.8 or later takes it by itself. With an older version choose it in **VOLUME > Audio output** and in **Settings > Transmit > Microphone**. |
| The headphone socket of the Raspberry Pi is silent | It does not work with this program. Use a USB headset, a USB sound card or Bluetooth. |
| Sound is too soft at 100 | Raise the second slider in the volume window, **Sound card itself**. Also turn up the wheel on the headset. |
| Sound only now and then | The squelch is too high: tap **SQL** and move the slider left. An orange **TSQ** means that only signals with the right CTCSS tone are heard: set **Receive** to **Off**. |
| Speech is distorted | Wrong mode: amateur and PMR = **FM**, broadcast = **WFM**, aircraft = **AM**, HF below 10 MHz = **LSB**, above = **USB**. |
| A broadcast station hisses | Tap **STEREO** and choose mono. |
| Bluetooth headset without sound | It must be **connected**, not only paired. Then choose it in **Audio output**: "(music, A2DP)" to listen only, "(headset + mic, HFP)" to transmit as well. |

## Transmitting

| What you see | What to do |
|---|---|
| **PTT** does nothing | Switch on **MENU > Settings > Transmit > Transmit allowed**. |
| **This radio cannot tune to ...** or transmitting on 2 m or 4 m does not work | An ADALM-Pluto as sold works from 325 to 3800 MHz only. 2 m and 4 m need a Pluto whose range was extended to 70-6000 MHz. HF needs a [transverter](Settings-Transverter). |
| **Transmitting is not possible at this sample rate**, and no sound either | Some ADALM-Plutos report a sample rate that is 1 Hz lower. Update to version 0.1.8 or later. |
| The key says **no TX** | This radio cannot transmit, for example an RTL-SDR. |
| TX is red but nobody hears you | Raise **TX POWER**: it starts at 0 %, for each screen separately. Is the antenna on **TX**? The radio itself gives only a few milliwatt: without an amplifier you do not get far. |
| The repeater does not open | Check the shift (box at the top right) and the CTCSS tone: tap **SQL** in mode FM, **Transmit**. |
| Transmitting stops by itself | The transmit timeout. Choose a longer time in the tab Transmit. |
| Red **MIC OFF** | The mute button of the headset is on. Press it again. Some headsets also switch the microphone off when its arm is up: turn it down. |
| They hear a carrier but no voice | Choose the right microphone in the tab Transmit and speak: the bar must move. With Bluetooth choose "(headset + mic, HFP)". On a PC: allow the microphone in the privacy settings of Windows. |

## Digital modes

| What you see | What to do |
|---|---|
| No text | Put the red line on the right frequency (**PRESET** has the usual ones), and wait: some modes only send now and then. Do you see the signal in the waterfall? |
| FT8, FT4, WSPR or JS8 decodes nothing | The clock must be right within a second. Check **Network > Network time (NTP)**. |
| RTTY gives nonsense | Try **RTTY reverse** in the tab Digital. |
| CW gives nonsense | Put the red line exactly on the signal. It must be a single station, clearly above the noise. |
| DMR, D-STAR or C4FM: text but no speech | The speech may be encrypted, or the voice decoder is set to a dongle that is not there: tab Digital. |
| MeshCore or Meshtastic hears nothing | The region and radio settings must be the same as those of the others: key **Settings** in the decoder screen. |
| A mode is missing in the list | The Windows version made with Visual Studio has no CW, FT8/FT4/WSPR and JS8. The Raspberry Pi has them all. |

## Measuring instruments

| What you see | What to do |
|---|---|
| **OVERLOAD** | Too much signal. Add an attenuator, lower the gain or raise the reference level. Never more than about 0 dBm (1 mW) into the Pluto. |
| The level is wrong | The levels are not calibrated. Measure a known signal once and enter the difference: [Spectrum analyser](Spectrum-analyser#amplitude), [Power meter](Power-meter#keys). Do not forget your attenuator. |
| The generator gives nothing | Press **RF OFF** so that it becomes **RF ON**. Transmitting must be allowed in the tab Transmit. |
| The network analyser does not start | It needs a radio that can transmit and receive at the same time: ADALM-Pluto or LimeSDR. Transmitting must be allowed. |
| **Cal.** is red | Something was changed after the calibration. Do it again. |
| The function generator gives nothing | Both outputs start switched off: tap **OUTPUT OFF** of the channel. |

## Network, updates and the rest

| What you see | What to do |
|---|---|
| No internet | Tab Network: is there an address? With Wi-Fi: is the country right, and the password? |
| The connection was lost after a change | Wait 90 seconds: without **Keep** the old setting comes back by itself. |
| The update fails | Check the internet connection and **Check for updates** again. Nothing is installed unless it is complete and signed. |
| **Less than 900 MB free** | The SD card is full. Use a larger one. |
| The clock is wrong | Tab Station: time zone. Tab Network: time from the internet. |
| DATV shows no camera | Use the refresh button. The line **Camera** in the tab Test takes a test picture. |
| You changed too much and lost your way | Tab Service, **Factory settings...**. A copy is kept, so you can go back. |

## Still not solved: send the service log

![The tab Service](https://raw.githubusercontent.com/wiki/GOnkelinx/plutosdr/images/screen_set_service.png)

1. Let the problem happen again.
2. **MENU > Settings > Service**: describe it in a few words at **What goes wrong?**
3. Put a USB stick in the Raspberry Pi and tap **Export to a USB stick**. Wait for "Saved". On a PC: **Export to a folder...**
4. Send the file `pluto-service-....zip` to the maker and say at what time it happened.

Passwords, keys, network names and your exact location are left out; your callsign is in it. **Do not attach the file to a public issue.** Describe the problem in an [issue](https://github.com/GOnkelinx/plutosdr/issues) and ask where to send it.

---
[Contents](Home)
