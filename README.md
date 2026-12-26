# K5HDM OpenD74 v1.00

Custom firmware for the **Kenwood TH-D74A** and **OpenD74-Studio**, a portable Windows x64 application for installing firmware, programming memories and managing the microSD card.

**[Download OpenD74-Studio for Windows](https://github.com/K5HDM/OpenD74/releases/download/v1.00/OpenD74-Studio-v1.00-x64.exe)** · [Illustrated installation guide (PDF)](https://github.com/K5HDM/OpenD74/releases/download/v1.00/K5HDM-OpenD74-v1.00-Screens-and-Setup.pdf) · [All v1.00 downloads](https://github.com/K5HDM/OpenD74/releases/tag/v1.00)

**Updated 26 December 2026** · Both public builds say v1.00 in Menu 991. The updated radio has **Menu 686** and **P25 Leveler → Enhanced**. If those are missing, download the refreshed installer even if Studio reports v1.00. Check for **P25 Enhanced** in its Firmware panel.

| Harris Light | Harris Dark |
| :---: | :---: |
| ![P25 receive in Harris Light](Harris-Light.png) | ![P25 receive in Harris Dark](Harris-Dark.png) |

The firmware renderer shows a simulated P25 call. **Menu 671** adds Harris Light and Harris Dark alongside Amber, Green, Blue and APX White. The optional day and night schedule changes a Harris layout at 07:00 and 19:00.

## Choose a download

| What you want | Download |
| --- | --- |
| Install and program from Windows x64 | [OpenD74-Studio EXE](https://github.com/K5HDM/OpenD74/releases/download/v1.00/OpenD74-Studio-v1.00-x64.exe) with the v1.00 patch and Python runtime |
| The same EXE plus Studio source, tests and build instructions | [OpenD74-Studio ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.00/OpenD74-Studio-v1.00-x64.zip) |
| Firmware source, command-line installer, editor, directories and verification logs | [K5HDM OpenD74 full ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.00/K5HDM-OpenD74-v1.00-full.zip) |
| Just the command-line installer, patch and utilities | [Compact firmware ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.00/K5HDM-OpenD74-v1.00.zip) |
| Operating instructions | [Offline HTML handbook](https://github.com/K5HDM/OpenD74/releases/download/v1.00/K5HDM-OpenD74-v1.00-Guide.html) · [Setup and recovery](START%20HERE.txt) · [Changelog](CHANGELOG.md) |

## Install on a TH-D74A

**This is experimental firmware and an unsigned Windows beta.** Flashing can erase settings or leave a radio unusable. Read the [illustrated guide](https://github.com/K5HDM/OpenD74/releases/download/v1.00/K5HDM-OpenD74-v1.00-Screens-and-Setup.pdf) first. You can use **Open sample** in Studio to explore the editor without connecting a radio.

1. Keep a copy of the [original Kenwood V1.11 updater](https://www.kenwood.com/i/products/info/amateur/thd74_update_e.html). Studio accepts the original ZIP or `TH-D74_V111_e.exe`. Kenwood firmware is not bundled.
2. Back up the radio and card. Set Menu 654 to Off if available. Each installation creates a new pairing for saved test keys. Keep your previous release for recovery.
3. Charge the battery, close other COM software and connect the normally powered D74 by direct USB. Use **COM + AF/IF Output** in Menu 980.
4. Run OpenD74-Studio. Choose **Firmware → Prepare v1.00** and select the Kenwood file. Check the target and both templates before clicking **Start installation**. The stock option restores Kenwood V1.11.
5. At each of the two programming prompts, switch off, hold **PTT + 1**, then switch on. Release the keys when Firmware Programming Mode appears. Never interrupt an active write. After both stages, restart normally when prompted.
6. Check **Menu 991 → v1.00** and **Menu 686 → Soft ID**. Verify your channel, shift, ID and clear transmit setting before use. Keep the volume low for the first check.

Use only frequencies, power levels and modes authorized for your station. The expanded transmit profile from earlier K5HDM builds remains present. Leave encryption off on amateur channels and hotspots. The bench key tools are experimental. Keep backups private.

## P25 receive tools

Start with the volume down. From the single-band home screen, hold **#/PF2** and release it.

| To change | Press |
| --- | --- |
| P25 Leveler | **Right → 5 → 1 → Down × 3 → ENT**. Choose **Enhanced** to start. |
| Replay level, global volume or live P25 gain | **Right → 6** then **6**, **7** or **8**, respectively |
| Live P25 level meter | **Right → 6 → 9 → 1** |
| P25 speaker gain on a memory | **Right → 6 → 9 → 4** |
| P25 Soft ID text | **Menu 686**. Leave it blank to follow MY. **Menu 651** enables it. |

Off and Standard keep the previous Off and On choices. Enhanced allows up to ±9 dB of gain correction and Strong up to ±12 dB. Strong may bring up background noise. The leveler only affects received P25 speech, including replay. Use Menu 677 to check saving. Keep a backup of the new UI51 files and the previous settings.

This update also extends eligible clear P25 replay to 40 seconds, adds call and signal comparisons, filters Recent 20, reduces competing Auto RX work during P25 and addresses the stray FM icon on the single-band display.

| Enhanced leveler | Live P25 meter |
| :---: | :---: |
| ![Emulated P25 leveler](P25-Leveler.png) | ![Emulated P25 meter](P25-Meter.png) |

## Display and navigation

From a single-band memory, hold and release **#/PF2**, then press **Right** for Tools. Tap **#** three times for page 4 or four times for page 5.

| Tools 4 | Tools 5 |
| --- | --- |
| **1** Recall recent channels | **5** Search YSF rooms by name |
| **2** Name four scan lists | **6** Save up to 20 Last Heard summaries without audio |
| **3** Recall favorite zones | **7** Set P25 talkgroups by memory |
| **4** Search channel names | **8** Choose a startup zone or hotspot |

OpenD74-Studio adds a guided installer, LCD mirroring, card display and startup preferences, zone and bulk edits, channel CSV import, selective TH-D74/TH-D75 memory import and optional GitHub release alerts. The TH-D75 is a file source only. Live programming targets the D74 running K5HDM v1.00.

## Verification and source

Two clean builds produced identical patches and templates. The DSP matches v0.52 byte for byte. Both firmware ZIPs and the Studio payload use the same patch. Software tests covered installer preparation, stock recovery, menus, persistence, level handling and TX regression. Windows launch, USB writes, on-air behavior and physical speaker performance still need field testing.

Use **K5HDM-OpenD74-v1.00-full.zip** for current firmware source and the **Studio ZIP** for its source. GitHub's automatic source downloads follow the original tag and may contain older packages.

[SHA-256 checksums](SHA256SUMS.txt) · [Previous v0.46 release](https://github.com/K5HDM/OpenD74/releases/tag/v0.46)

This independent K5HDM build is based on [OpenD74 by cspencer49519 and contributors](https://github.com/cspencer49519/OpenD74). The full firmware archive includes the original source, acknowledgments and licenses. OpenD74 is distributed under [GPL v2 or later](LICENSE). The Studio ZIP contains its GPL v3 source, build instructions and third-party notices in `Source/app/NOTICES.txt`.
