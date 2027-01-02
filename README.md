# rdiospot

**A simplex SvxLink hotspot for the [rdio board](https://github.com/loopmasta/rdio).** Your FM radio (handheld, mobile or base station) talks on one fixed 2 m or 70 cm frequency to the board's SA818S / DRA818 module, and the ESP32 carries the audio over Wi-Fi to the talk groups of [FM-Funknetz](https://www.fm-funknetz.de) (SvxReflector protocol 2).

```text
FM radio  <-- RF, simplex -->  rdio board (SA818S / DRA818 + ESP32)  <-- Wi-Fi -->  FM-Funknetz reflector
```

**Install:** [loopmasta.github.io/rdiospot](https://loopmasta.github.io/rdiospot/), from the browser over USB (Chrome or Edge on a computer).

This repository holds the documentation and the firmware images. Version 0.2.24.

## Features

- Simplex hotspot: received RF goes to the selected talk group, audio from the talk group is transmitted to your radio. Received RF has priority, the transmitter is dropped after 3 s without audio.
- **Time-out timer (TOT)** in both directions: one talk lasts at most 1 to 10 minutes (5 by default, set on the page). The rest of a longer talk is not relayed, so a stuck PTT or noise on the channel does not keep the talk group busy. A short roger beep tells you: at the cut for a talk from the network, after you release the PTT for your own talk.
- 2 m (134 to 174 MHz) or 70 cm (400 to 480 MHz), chosen once during the setup. Frequency, CTCSS, squelch, bandwidth 12.5 or 25 kHz.
- Transmit power low (0.5 W, the default) or high (1 W).
- Monitored talk groups: up to 10, shown as chips on the page: tap one to make it your TG, × removes it. With **Switch to an active monitored TG** ticked, the hotspot switches to a monitored TG when somebody starts to talk there and your TG has been quiet for 30 s, stays while the conversation goes on (keying your radio answers on that TG), and goes back to your TG after 30 s of quiet.
- Web page on the hotspot itself: talk group, radio settings, levels to and from the server, reflector login, station info, Wi-Fi. It shows the link state, who is talking, receive and transmit live, in colour. The talk group in the status links to its page on the FM-Funknetz dashboard, the callsign of the talker to its QRZ page. Radio settings, including the transmit power, apply together with **Set radio**.
- Nothing waits for a transmission: a new tuning, a Wi-Fi change or a firmware update ends a running transmission instead of waiting for the end of a long talk. After a new tuning the rest of the talk goes out on the new frequency.
- Short start-up wait: the radio module lets audio through only 0.3 to 1.3 s after it starts to transmit. rdiospot waits for a short part of that (0.1 to 0.3 s), so if someone speaks immediately after keying, the first word can be cut off. It then plays the talk 15 % faster (same pitch, speech pauses at double speed) until it has caught up, so you hear the end on time and can answer.
- Audio: Opus 8 kHz to the server; a limiter keeps the transmit audio inside the deviation.
- **Equalizer** (off by default): fits the sound to the speaker of your radio. Three bands with adjustable frequency, gain and width, and a live curve on the page; changes apply at once, also while somebody talks, and are stored. With a preset for the internal speaker of the ICOM IC-705, made from a measurement.
- The reflector key is stored encrypted and never sent back to a client; the same goes for the Wi-Fi password.
- Optional station info (operator, locator, location, website) for the FM-Funknetz dashboard; the hotspot shows up there as type hotspot.
- Found on the network as `rdiospot-<callsign>.local` (Bonjour service `_svxhotspot._tcp`). The page also shows the hotspot's IP address, for computers that cannot resolve `.local` names.
- The blue LED of the ESP32 board is on while the hotspot transmits.
- **Identify** button: the blue LED lights for half a second (during a transmission it goes off for half a second), to find one board among several.
- Control interface for other programs: a WebSocket with JSON messages, see [docs/protocol.md](docs/protocol.md).

The page on the hotspot, with example data:

<table>
  <tr>
    <td align="center" valign="top">
      <img src="docs/images/status.png" width="380" alt="Top of the hotspot's web page: logo, version, and the status card, tinted red during a transmission, with the IP address, the link state, the talk group and the talker"><br>Status, while a talk is transmitted<br><br>
      <img src="docs/images/talkgroups.png" width="380" alt="Talk group section of the page: the talk group, the monitored talk groups with the current one highlighted, and the switch to follow an active one"><br>Talk groups
    </td>
    <td align="center" valign="top"><img src="docs/images/equalizer.png" width="380" alt="The equalizer on the hotspot's web page with the IC-705 speaker preset: curve, and frequency, gain and width of three bands"><br>Equalizer with the IC-705 speaker preset</td>
  </tr>
</table>

## What you need

- An rdio board with an SA818S / DRA818 module for the band you want (hardware in the [rdio repository](https://github.com/loopmasta/rdio/tree/main/hardware/radio)).
- A 2.4 GHz Wi-Fi network with internet access.
- An amateur radio licence, your callsign and its reflector key from FM-Funknetz.
- An FM radio on the same frequency: handheld, mobile or base station.

## Install

Open [loopmasta.github.io/rdiospot](https://loopmasta.github.io/rdiospot/) in Chrome or Edge on a computer, connect the board over USB and press **Install rdiospot**.

- Tick **Erase device** for the first install, or if the board ran other firmware before.
- For an update leave it unticked: the settings are kept.

## First setup

1. Join the Wi-Fi network **rdiospot** (password `12345678`) and open `http://192.168.4.1`.
2. Choose the band of your module: **2 m** or **70 cm**. It can only be chosen here, during the setup.
3. Enter your Wi-Fi network and its password and press **Join**. The hotspot restarts and joins your network. If the join fails, it opens the `rdiospot` network again.
4. Open `http://rdiospot.local` and enter your **callsign** and your **reflector key**. The hotspot logs in to FM-Funknetz and selects talk group 9990 (the parrot).
5. Set the **frequency** of your radio and pick a **talk group**. Add **monitored TGs** if you like.

From then on the page is at `http://rdiospot-<callsign>.local` (lower case). If your computer cannot open `.local` names (some Linux systems), use the IP address shown at the top of the page.

Only one page or program is connected at a time: when a new one connects, the one before is closed (the page then says so and stops reconnecting).

## Reset

Hold the **BOOT** button for 5 s while rdiospot runs. The Wi-Fi network is forgotten and the setup network `rdiospot` comes back. Callsign, key, talk group, station info and band are kept. For a complete reset, install again with **Erase device** ticked.

## Hardware

rdiospot runs on the rdio board: an ESP32 DevKit with an SA818S / DRA818 module.

<table>
  <tr>
    <td align="center">Top: ESP32 DevKit, SMA jack</td>
    <td align="center">Bottom: radio module, SMA jack</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/rdio-board-top.png" width="420" alt="Photo of the assembled rdio board from the top: ESP32 DevKit plugged on, right-angle SMA jack"></td>
    <td align="center"><img src="docs/images/rdio-board-bottom.png" width="420" alt="Photo of the assembled rdio board from the bottom: radio module and SMA jack"></td>
  </tr>
</table>

| Function | ESP32 pin |
|---|---|
| UART to the module | GPIO17 TX, GPIO16 RX, 9600 baud |
| PTT | GPIO21 (open drain, low = transmit) |
| Squelch | GPIO22 (low = signal) |
| Power H/L | GPIO19 (open drain, low = 0.5 W, released = 1 W) |
| Receive audio | GPIO34 (ADC) |
| Transmit audio | GPIO25 (DAC) |

## Status

**Version 0.2.24 is feature complete, and development is finished.**

Works on air on 2 m (tested with 0.2.5; 0.2.6 changes the status box on the page; 0.2.7 added a boom filter, replaced in 0.2.24; 0.2.8 only changes wording on the page; 0.2.9 and 0.2.10 change the page; 0.2.11 ends a transmission for a new tuning, a Wi-Fi change or an update (the new tuning tested during a transmission on air); 0.2.12 only moves the connection dot on the page; 0.2.13 only adds links on the page; the complete first word of 0.2.14 tested on air with a second board and on FM-Funknetz; the transmit LED of 0.2.15 tested on air; 0.2.16 shortens the wait at the start of a talk, chosen by ear on several busy talk groups; 0.2.17 makes the transmit time limit a setting and fixes the findings of a code review: the time limit and a new tuning during a transmission tested on air, going back to the old version after a failed update not tested; 0.2.18 keeps the end of a talk in one piece after a short network stall: the fix tested on a computer, normal talks checked on air; 0.2.19 drops a browser that has stalled, for example a phone out of Wi-Fi range, instead of waiting for it: tested on the hotspot, receiving during a stall not tested; 0.2.20 refuses pages of other websites and messages that are nested too deeply, both tested on the hotspot; 0.2.21 limits talks in both directions and adds the roger beep, both tested on air, and allows 10 monitored TGs; 0.2.24 replaces the boom filter with the equalizer, whose IC-705 preset was checked by ear on air. If the boom filter was on, set a band of the equalizer to 400 Hz, -6 dB, Q 1 for the same effect): receive and transmit tested through talk group 9990 (the FM-Funknetz parrot), switching to monitored TGs tested on air. The transmit and receive levels were set by ear and with the receive level log; the deviation has not been measured with an instrument yet. 70 cm has not been tested on air.

## Documentation

- [docs/protocol.md](docs/protocol.md): the control interface (WebSocket, JSON) and the over-the-air update.
- [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md): the open-source software inside the firmware image.

## License

[MIT](LICENSE) for rdiospot. The firmware image contains third-party software under its own licenses, see [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md).
