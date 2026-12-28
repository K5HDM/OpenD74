# K5HDM OpenD74 v1.05

**[Download OpenD74 CPS for Windows x64](https://github.com/K5HDM/OpenD74/releases/download/v1.05/OpenD74-CPS-v1.05-x64.exe)** · [Installation and recovery](START%20HERE.txt) · [All downloads](https://github.com/K5HDM/OpenD74/releases/tag/v1.05) · [Wiki](https://github.com/K5HDM/OpenD74/wiki)

OpenD74 adds P25 Phase 1, YSF, NXDN and DMR to the Kenwood TH-D74A. The Windows programming app, formerly OpenD74 Studio, includes the matching firmware installer, keyloader and microSD tools. The TH-D75 is supported for memory import only.

> **Experimental firmware and unsigned Windows software.** Back up the radio and entire card first. Keep your previous installer for rollback. A flash can erase settings or leave a radio unusable. Use only where authorized.

## Install v1.05

1. Set Menu 654 to Off. Close other radio software and use a charged battery and a reliable USB data cable.
2. Open CPS and select **Firmware → Prepare v1.05**. Select your original [Kenwood TH-D74 V1.11 updater](https://www.kenwood.com/i/products/info/amateur/thd74_update_e.html) EXE or ZIP. The stock updater is not included.
3. Wait for both local checks to pass. Follow the installer through both stages. Never unplug the radio during a write.
4. Restart normally. Check **Menu 991 → v1.05**, confirm **TX CLR** and verify your memories. Each installation creates a new pairing. Re-enroll any saved test keys, including A and B.

If Menu 991 already shows v1.05, open the matching CPS and skip the flash.

## What's new

### Four P25 key slots

| Menu | Setting | Use |
| --- | --- | --- |
| 654 | P25 Secure TX | Global On/Off switch |
| 657 | P25 TX Key | Select A or B for P25 AES-256, C or D for legacy DES-OFB |
| 658 | P25 RX Key | Auto matches the algorithm and Key ID, or select a single slot |

The keyloader can load temporary RX-only keys, load temporary RX/TX keys or save individual slots to a paired microSD. Incoming calls leave the TX selection unchanged. A missing or RX-only key blocks secure voice transmission.

Use disposable keys only on an isolated, authorized bench. DES-OFB is included for legacy interoperability. The radio, card and USB connection are unsuitable for operational secrets. Leave encryption off on amateur channels and hotspots.

<details>
<summary>View the four-slot CPS keyloader</summary>

![OpenD74 CPS with four empty test slots](CPS-Keyloader.png)

</details>

### Recent 20 and recording

Hold and release **#/PF2** in single-band view, then press **Down → ENT**. Repeated calls on the same route share a row. Press **ENT** on a group to see individual calls, then **4** to play or stop a marked clip. The number in parentheses counts all turns, including calls without recordings.

Press **5** in Recent 20 to open recording settings. Use fixed P25 with Auto RX off and a writable card. Clip saving defaults to Off. Only eligible clear P25 group calls can be saved. Keep recordings and backups private.

### CPS tools

Use CPS to edit memories and soft keys, compare programming, check pending changes, configure hotspot banks, play recordings and export WAV or CSV. In **Databases**, preview online directory updates and review changes before writing the card. No personal caller database is bundled.

## Radio screens

| Harris Light | Harris Dark |
| --- | --- |
| ![Harris Light](Harris-Light.png) | ![Harris Dark](Harris-Dark.png) |

| P25 leveler | Live meter |
| --- | --- |
| ![P25 leveler](P25-Leveler.png) | ![P25 meter](P25-Meter.png) |

## Downloads

| File | Contents |
| --- | --- |
| [Windows CPS](https://github.com/K5HDM/OpenD74/releases/download/v1.05/OpenD74-CPS-v1.05-x64.exe) | Portable x64 app with the firmware installer |
| [CPS with source](https://github.com/K5HDM/OpenD74/releases/download/v1.05/OpenD74-CPS-v1.05-x64.zip) | App, source code, tests and build instructions |
| [Standalone installer](https://github.com/K5HDM/OpenD74/releases/download/v1.05/K5HDM-OpenD74-v1.05.zip) | Python installer, firmware patch and helpers |
| [Full firmware source](https://github.com/K5HDM/OpenD74/releases/download/v1.05/K5HDM-OpenD74-v1.05-full.zip) | Source, installer, build notes and test results |
| [Illustrated menu guide](https://github.com/K5HDM/OpenD74/releases/download/v1.05/OpenD74-v1.05-Guide.html) | Download and open locally to search 34 screens |
| [SHA-256 checksums](SHA256SUMS.txt) | Verify all five downloads |

## Verification and credits

A clean rebuild reproduced the ARM and DSP images and the installer patch byte for byte. All 53 CPS tests passed. Simulated RX audio matched the previous build. Physical TH-D74 operation, radio-to-radio interoperability, USB programming and Windows launch remain unverified for this build.

Based on [OpenD74 by cspencer49519 and contributors](https://github.com/cspencer49519/OpenD74). Firmware is distributed under [GPL v2 or later](LICENSE). The CPS ZIP contains its GPL v3 source and third-party notices. See each source package for credits and license terms. This is an independent community project.
