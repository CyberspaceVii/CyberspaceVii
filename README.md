<div align="center">

<a href="https://www.cyberspace7.org"><img src="assets/c7-logo.png" alt="cyberspace7 logo" width="260" /></a>

**Giving cheap, forgotten and surveillance-laden hardware back to its owners.**

[cyberspace7.org](https://www.cyberspace7.org) · [Android devices](#android-devices) · [Other projects](#other-projects) · [Support the work](#support-the-work)

</div>

---

## About

<img src="assets/mascot.png" alt="The cyberspace7 mascot: a stitched-up, grinning dog head on a man in a black suit, wearing a hex-pattern tie" width="200" align="right" />

cyberspace7 takes budget phones, tablets and salvaged boards, the kind nobody writes guides for, and makes them ours again. We unlock and root them, write custom kernels, strip out factory updaters, telemetry and carrier bloat, and document every step honestly so anyone can repeat it or undo it.

We have mad respect for the people pushing flagships and bleeding-edge hardware forward. Still, there's something rewarding about taking a device that was once loved and is now forgotten in a drawer and giving it new life and a new purpose.

Each repository has its own requirements, install steps and downloads. Read its README before flashing anything.

<br clear="right" />

## Android devices

| Device | Unlock, root and kernel | Privacy and updates | Debloat | Extras |
| --- | --- | --- | --- | --- |
| [Foxxd A67L Gen 2](#foxxd-a67l-gen-2) | ✔ | ✔ | ✔ | ✔ |
| [Foxxd A67L Gen 1](#foxxd-a67l-gen-1) | | ✔ | ✔ | ✔ |
| [Pritom Max 10 (M10_R01)](#pritom-max-10-m10_r01) | ✔ | ✔ | ✔ | |

### Foxxd A67L Gen 2

| Category | Project | What it does |
| --- | --- | --- |
| Kernel and root | [A67L G2 Kernel](https://github.com/CyberspaceVii/kernel-a67lg2) | Custom GKI kernel with KernelSU Next, SUSFS and NoMount. |
| | [SUSFS Config](https://github.com/CyberspaceVii/susfs-config-a67lg2) | Boot-time SUSFS configuration for reported bootloader state and root hiding. |
| Privacy and updates | [Bluestone](https://github.com/CyberspaceVii/bluestone-a67lg2) | Blocks Rsota and Google firmware installation and keeps OTA offers for inspection. |
| | [Degoogler](https://github.com/CyberspaceVii/degoogler-a67lg2) | Choose how much Google to keep, from trimming telemetry to preparing for microG. |
| | [Hubble Null Corrector](https://github.com/CyberspaceVii/hubble-null-corrector-a67lg2) | Disables the factory Hubble/Canary component through boot-time properties. |
| Debloat | [Debloat](https://github.com/CyberspaceVii/debloat-a67lg2) | Choose which preinstalled carrier apps and factory tools to remove. |
| Extras | [Enable Tether](https://github.com/CyberspaceVii/enable-tether-a67lg2) | Enables hotspot sharing through the regular mobile-data APN. |
| | [The Artful Dodger](https://github.com/CyberspaceVii/artfuldodger-a67lg2) | Captures screenshots of `FLAG_SECURE` windows while leaving their flags intact. |
| | [FM Speaker Enable](https://github.com/CyberspaceVii/fmspeakerenable-a67lg2) | Plays FM radio through the speaker on the internal antenna, no wired headphones needed. |
| | [Bootysplash](https://github.com/CyberspaceVii/bootysplash-a67lg2) | Custom power-on logo, boot animation and boot sound. |

### Foxxd A67L Gen 1

| Category | Project | What it does |
| --- | --- | --- |
| Privacy and updates | [Bluestone](https://github.com/CyberspaceVii/bluestone-a67lg1) | Disables the factory Redstone/Rsota firmware updater. |
| Debloat | [Debloat](https://github.com/CyberspaceVii/debloat-a67lg1) | Choose which preinstalled bloatware, carrier apps and factory tools to remove. |
| Extras | [FM Speaker Enable](https://github.com/CyberspaceVii/fmspeakerenable-a67lg1) | Plays FM radio through the speaker on the internal antenna, no wired headphones needed. |
| | [Bootysplash](https://github.com/CyberspaceVii/bootysplash-a67lg1) | Custom power-on logo, boot animation and boot sound. |

### Pritom Max 10 (M10_R01)

| Category | Project | What it does |
| --- | --- | --- |
| Unlock and root | [M10 Unlock Tools](https://github.com/CyberspaceVii/unlock-tools-pritom-m10) | Firmware-dump scripts, an offline U-Boot unlock patcher and a backup/unlock/root runbook. |
| Privacy and updates | [AdDowns](https://github.com/CyberspaceVii/addowns-pritom-m10) | Disables the preinstalled ADUPS/incar firmware updater. |
| | [Degoogler](https://github.com/CyberspaceVii/degoogler-pritom-m10) | Choose how much Google to keep, from trimming telemetry to preparing for microG. |
| Debloat | [Debloat](https://github.com/CyberspaceVii/debloat-pritom-m10) | Choose which preinstalled apps to remove during installation. |

## Other projects

| Category | Project | What it does |
| --- | --- | --- |
| Radio / SDR | [deepdownlow](https://github.com/CyberspaceVii/deepdownlow) | HackRF One spectrum sweeper with signal ranking, band identification, FCC license lookups and JSON export. |
| Graphics / image editing | [Curvaceous Clipper](https://github.com/CyberspaceVii/curvaceousclipper) | Local AI background and subject removal for GIMP, with editable masks and refinement brushes. |
| Desktop / screensavers | [4ft3rd4rk](https://github.com/CyberspaceVii/4ft3rd4rk) | Winged toasters dive into a crimson tub: a screensaver for KDE Plasma, GNOME, XScreenSaver and Wayland compositors. |
| Games | [XEvil (WebAssembly)](https://github.com/CyberspaceVii/xevil-wasm) | XEvil 2.1 beta in the browser via WebAssembly and an Xlib-on-SDL2 shim; single-player against the game's AI. |
| | [Wheel of Misfortune](https://github.com/CyberspaceVii/wheel-of-misfortune) | Self-hosted spin-the-wheel party game for two adults (18+), with weighted dare wheels, an in-browser editor and text-to-speech. |
| | [Wheel of Misfortune for Android](https://github.com/CyberspaceVii/wheel-of-misfortune-android) | The same game as a self-contained APK: offline, no server, no internet permission. |

## Support the work

cyberspace7 is perpetually experiencing sustained downward wealth mobility and operates in a resource-constrained environment (we're poor). Everything here is free and stays free. If something saved you a brick, an afternoon or a trip to the landfill and you feel like chipping in, it's genuinely appreciated. If not, that's fine too. Using it, starring it or filing a good bug report helps as well.

### Crypto

Scan with a wallet app, tap on mobile, or copy the address.

| Bitcoin | Solana | Monero |
| :---: | :---: | :---: |
| <a href="bitcoin:bc1qee2he887xv7uxlp23rdp4zha83rxjqt7nxj84x"><img src="assets/donate-btc.png" alt="Bitcoin donation QR code" width="180" /></a> | <a href="solana:pqkbagrk7iGrq4k5Xt69GfKEN3QmnJ8xBMhdJjgxiTZ"><img src="assets/donate-sol.png" alt="Solana donation QR code" width="180" /></a> | <a href="monero:49XfYbsswxZXWorkDnvEnjcHpYKwcunT9PkfgiHtoh5MUwKNVyK4bpmMzhPLZbhetY6rPv6rKkktw87b3HRTWoHaDyC3pq1"><img src="assets/donate-xmr.png" alt="Monero donation QR code" width="180" /></a> |

**Bitcoin**
```
bc1qee2he887xv7uxlp23rdp4zha83rxjqt7nxj84x
```

**Solana**
```
pqkbagrk7iGrq4k5Xt69GfKEN3QmnJ8xBMhdJjgxiTZ
```

**Monero**
```
49XfYbsswxZXWorkDnvEnjcHpYKwcunT9PkfgiHtoh5MUwKNVyK4bpmMzhPLZbhetY6rPv6rKkktw87b3HRTWoHaDyC3pq1
```

### Hardware

The wasteland runs on salvage. Old phones, tablets, dev boards, SDRs, programmers, cables, dead laptops, devices with cracked screens or forgotten passwords: if it's gathering dust and you'd rather see it get a second life than end up in a landfill, we'd love to give it one. Open an issue on [this repository](https://github.com/CyberspaceVii/CyberspaceVii/issues) or get in touch through [cyberspace7.org](https://www.cyberspace7.org) to work out the details.
