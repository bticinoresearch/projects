# BTicino intercom community projects

A list of community projects for BTicino video intercoms (Classe 100X, Classe 300X and Classe 300EOS): rooting tools, software that runs on the unit, and Home Assistant / HomeKit integrations.

> [!NOTE]
> None of these projects is affiliated with BTicino or Legrand. Rooting or flashing modified firmware can brick your unit and void your warranty. Read each project's documentation before you start.

## At a glance

| Project | C100X | C300X | C300EOS | Firmware | Needs root | Last commit |
|---|:-:|:-:|:-:|---|:-:|---|
| [bticinoClasse300x](#bticinoclasse300x) | 🟡 | ✅ | | 1.x | builds it | ![](https://img.shields.io/github/last-commit/fquinto/bticinoClasse300x?label=) |
| [bticino_bridge](#bticino_bridge) | | ✅ | | 1.x | ✅ | ![](https://img.shields.io/github/last-commit/fquinto/bticinoClasse300x?path=bticino_bridge&label=) |
| [intercom-firmware-tool](#intercom-firmware-tool) | ✅ | ✅ | | 1.x | builds it | ![](https://img.shields.io/github/last-commit/jorgeavlobo/intercom-firmware-tool?label=) |
| [bticino-c100x-firmware-tools](#bticino-c100x-firmware-tools) | ✅ | | | 1.5.8 | builds it | ![](https://img.shields.io/github/last-commit/daniel-sc/bticino-c100x-firmware-tools?label=) |
| [c300x-root](#c300x-root) | | ✅ | | 2.0.2, 3.0.6 | provides it | ![](https://img.shields.io/github/last-commit/davemajor/c300x-root?label=) |
| [bticino-c300x-usb-root](#bticino-c300x-usb-root) | | ✅ ¹ | | 3.0.6 · C3X2 1.x | provides it | ![](https://img.shields.io/github/last-commit/davemajor/bticino-c300x-usb-root?label=) |
| [c300x-controller](#c300x-controller) | ✅ | ✅ | | 1.x ² | ✅ | ![](https://img.shields.io/github/last-commit/slyoldfox/c300x-controller?label=) |
| [c300x-dashboard](#c300x-dashboard) | 🟡 | ✅ | | 1.x ² | ✅ | ![](https://img.shields.io/github/last-commit/slyoldfox/c300x-dashboard?label=) |
| [ha-bticino-c300x](#ha-bticino-c300x) | | ✅ | | 1.7.x, 2.0.2, 3.0.6 | ✅ | ![](https://img.shields.io/github/last-commit/memphi2/ha-bticino-c300x?label=) |
| [BTicino-GO-Integration](#bticino-go-integration) | ✅ | ✅ | | not stated ² | ✅ | ![](https://img.shields.io/github/last-commit/abeilprincipino/BTicino-GO-Integration?label=) |
| [bticino_intercom](#bticino_intercom) | ✅ | ✅ | ✅ | Netatmo cloud | ❌ | ![](https://img.shields.io/github/last-commit/k-the-hidden-hero/bticino_intercom?label=) |
| [bticino-hometouch-homekit](#bticino-hometouch-homekit) | | | | HOMETOUCH only | ❌ | ![](https://img.shields.io/github/last-commit/bubez81/bticino-hometouch-homekit?label=) |

✅ supported · 🟡 option exists but not validated · ❌ not needed

¹ Also supports the Classe 300X v2 ("C3X2", model 344743).
² The project doesn't state a version; see the project's notes below.

## Which firmware do I have?

Firmware numbering is not used the same way across projects, so check your unit before choosing a tool.

- **The phone app tells you which platform your unit is on.**
  - **BTicino Door Entry** (Legrand cloud): the older 1.x line. Most rooting tools and on-device projects target this line.
  - **Home + Security** (Netatmo cloud): use a cloud integration such as [bticino_intercom](#bticino_intercom).
- **Classe 300X (344642) also exists with firmware 2.0.2 and 3.0.6.** [c300x-root](#c300x-root), [bticino-c300x-usb-root](#bticino-c300x-usb-root) and [ha-bticino-c300x](#ha-bticino-c300x) support it.
- **The Classe 300X v2 (C3X2, 344743) is different hardware.** Its firmware numbering starts again at 1.x.

---

## 🔓 Rooting and firmware tools

### bticinoClasse300x

[![last commit](https://img.shields.io/github/last-commit/fquinto/bticinoClasse300x)](https://github.com/fquinto/bticinoClasse300x/commits/main)
[![stars](https://img.shields.io/github/stars/fquinto/bticinoClasse300x)](https://github.com/fquinto/bticinoClasse300x)

**Maintainer:** [fquinto](https://github.com/fquinto) · **Devices:** Classe 300X (C100X option not validated) · **Firmware:** 1.x (tested on 1.7.17 and 1.7.19)

Turns the official firmware you already own into a rooted image, which you flash with MyHOME Suite. It also includes [bticino_bridge](#bticino_bridge) to connect the unit to Home Assistant. Tested on a Classe 300X13E (hardware 2.0).

### intercom-firmware-tool

[![last commit](https://img.shields.io/github/last-commit/jorgeavlobo/intercom-firmware-tool)](https://github.com/jorgeavlobo/intercom-firmware-tool/commits/main)
[![release](https://img.shields.io/github/v/release/jorgeavlobo/intercom-firmware-tool)](https://github.com/jorgeavlobo/intercom-firmware-tool/releases/latest)

**Maintainer:** [jorgeavlobo](https://github.com/jorgeavlobo) · **Devices:** Classe 300X, Classe 100X · **Firmware:** 1.x

Windows tool that downloads and checks the official firmware, then builds a modified image. The image adds an MQTT daemon for Home Assistant and an on-device ffmpeg + go2rtc RTSP camera stream. You flash the image yourself with MyHOME Suite.

### bticino-c100x-firmware-tools

[![last commit](https://img.shields.io/github/last-commit/daniel-sc/bticino-c100x-firmware-tools)](https://github.com/daniel-sc/bticino-c100x-firmware-tools/commits/main)
[![release](https://img.shields.io/github/v/release/daniel-sc/bticino-c100x-firmware-tools)](https://github.com/daniel-sc/bticino-c100x-firmware-tools/releases/latest)

**Maintainer:** [daniel-sc](https://github.com/daniel-sc) · **Devices:** Classe 100X (Door Entry, hardware family `02.*.*`) · **Firmware:** 1.5.8 (2.x not supported)

Command-line tool for macOS (Apple Silicon) and x86-64 Linux that builds custom firmware and flashes it to the unit. It:

- downloads and checks the official firmware, or uses your own copy
- adds optional SSH access and an MQTT bridge for intercom events and OpenWebNet commands
- blocks vendor updates by default
- flashes over USB, or over SSH on your network

No MyHOME Suite needed. USB flashing has been tested on real hardware on macOS; Ubuntu Desktop support is experimental.

### c300x-root

[![last commit](https://img.shields.io/github/last-commit/davemajor/c300x-root)](https://github.com/davemajor/c300x-root/commits/main)

**Maintainer:** [davemajor](https://github.com/davemajor) · **Devices:** Classe 300X (344642, i.MX6) · **Firmware:** 2.0.2, 3.0.6

Gets into the hardware through a UART console and i.MX6 serial download. Covers:

- recovering a unit with its stock firmware
- building a minimal rooted image with its own SSH daemon
- turning off the firmware auto-updater

You need to solder for this one.

### bticino-c300x-usb-root

[![last commit](https://img.shields.io/github/last-commit/davemajor/bticino-c300x-usb-root)](https://github.com/davemajor/bticino-c300x-usb-root/commits/main)

**Maintainer:** [davemajor](https://github.com/davemajor) · **Devices:** Classe 300X, Classe 300X v2 (C3X2) · **Firmware:** C300X 3.0.6; C3X2 1.1.2 and 1.2.1 (1.0.8 and 1.1.5 checked by analysis only)

Roots the unit through its USB storage volume, without soldering. Gives you root SSH, blocks firmware updates, and keeps root access across reboots. C300X firmware 2.0.2 isn't supported yet.

---

## 🧩 Software that runs on the unit

### bticino_bridge

[![last commit](https://img.shields.io/github/last-commit/fquinto/bticinoClasse300x?path=bticino_bridge)](https://github.com/fquinto/bticinoClasse300x/tree/main/bticino_bridge)

**Maintainer:** [fquinto](https://github.com/fquinto) · **Devices:** Classe 300X · **Firmware:** 1.x, rooted

Go bridge that runs on the unit. It connects the intercom to:

- Home Assistant (MQTT)
- Apple HomeKit
- a Svelte web dashboard
- a REST API
- an RTSP live video stream

### c300x-controller

[![last commit](https://img.shields.io/github/last-commit/slyoldfox/c300x-controller)](https://github.com/slyoldfox/c300x-controller/commits/main)
[![stars](https://img.shields.io/github/stars/slyoldfox/c300x-controller)](https://github.com/slyoldfox/c300x-controller)

**Maintainer:** [slyoldfox](https://github.com/slyoldfox) · **Devices:** Classe 300X, Classe 100X · **Firmware:** 1.x (from community reports; the README doesn't say), rooted

*"The API that BTicino never had."* A Node.js service on the unit that offers:

- door unlock (with multiple locks)
- doorbell and lock events
- voicemail and ringer control
- MQTT
- WebRTC with a built-in SIP client and RTSP server
- HomeKit, including HomeKit Secure Video recordings

### c300x-dashboard

[![last commit](https://img.shields.io/github/last-commit/slyoldfox/c300x-dashboard)](https://github.com/slyoldfox/c300x-dashboard/commits/main)
[![stars](https://img.shields.io/github/stars/slyoldfox/c300x-dashboard)](https://github.com/slyoldfox/c300x-dashboard)

**Maintainer:** [slyoldfox](https://github.com/slyoldfox) · **Devices:** Classe 300X (C100X untested) · **Firmware:** 1.x (same as c300x-controller), rooted

Adds touch pages to the intercom's own screen so you can control other home automation devices from it. Each page can show:

- badges with entity states
- camera images
- on/off switches
- action buttons

You can also draw energy-flow diagrams. The data comes from [c300x-controller](#c300x-controller) (version 2024.8.1 or later), which can pull it from Home Assistant. You can also serve your own JSON file instead.

---

## 🏠 Home Assistant and HomeKit integrations

### ha-bticino-c300x

[![last commit](https://img.shields.io/github/last-commit/memphi2/ha-bticino-c300x)](https://github.com/memphi2/ha-bticino-c300x/commits/main)
[![stars](https://img.shields.io/github/stars/memphi2/ha-bticino-c300x)](https://github.com/memphi2/ha-bticino-c300x)

**Maintainer:** [memphi2](https://github.com/memphi2) · **Devices:** Classe 300X (344642, 344643) · **Firmware:** 1.7.x, 2.0.2, 3.0.6

A local Home Assistant integration with a small agent on the unit. Features:

- live video
- ring calls and talkback
- door and light control
- display pages

Each release is tested on firmware 1.7.19. The first install needs root or SSH access.

### BTicino-GO-Integration

[![last commit](https://img.shields.io/github/last-commit/abeilprincipino/BTicino-GO-Integration)](https://github.com/abeilprincipino/BTicino-GO-Integration/commits/main)
[![release](https://img.shields.io/github/v/release/abeilprincipino/BTicino-GO-Integration)](https://github.com/abeilprincipino/BTicino-GO-Integration/releases/latest)

**Maintainer:** [abeilprincipino](https://github.com/abeilprincipino) · **Devices:** Classe 300X, Classe 100X · **Firmware:** not stated, rooted

Home Assistant integration and dashboard card for [BTicino GO Companion](https://github.com/abeilprincipino/BTicino-GO-Companion), a service that runs on the unit. Shows the camera, rings on incoming calls, and lets you answer, talk and unlock from a dashboard or a notification. Also saves short ring video clips.

### bticino_intercom

[![last commit](https://img.shields.io/github/last-commit/k-the-hidden-hero/bticino_intercom)](https://github.com/k-the-hidden-hero/bticino_intercom/commits/main)
[![stars](https://img.shields.io/github/stars/k-the-hidden-hero/bticino_intercom)](https://github.com/k-the-hidden-hero/bticino_intercom)
[![HACS](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz)

**Maintainer:** [k-the-hidden-hero](https://github.com/k-the-hidden-hero) · **Devices:** Classe 100X, Classe 300X, Classe 300EOS, EasyKit · **Firmware:** Netatmo cloud units ("Home + Security" app)

A cloud integration that needs no root. It connects through the Netatmo cloud. Features:

- WebRTC live video
- call events
- door locks
- staircase lights
- talkback

It doesn't work with units that use the older "BTicino Door Entry" app.

---

## 🔔 Other BTicino systems

### bticino-hometouch-homekit

[![last commit](https://img.shields.io/github/last-commit/bubez81/bticino-hometouch-homekit)](https://github.com/bubez81/bticino-hometouch-homekit/commits/main)

**Maintainer:** [bubez81](https://github.com/bubez81) · **Devices:** BTicino HOMETOUCH (not the 100X, 300X or 300EOS) · **Firmware:** no changes needed

Homebridge plugin and Home Assistant integration that sign in to the HOMETOUCH gateway as one more phone. They give you:

- ring notifications
- live view with sound
- talk to the door
- open gates

This project is experimental.
