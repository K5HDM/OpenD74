# K5HDM OpenD74 v1.06

**[Download OpenD74 CPS v1.06.1 for Windows x64](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-CPS-v1.06.1-x64.exe)** · [Installation and recovery](START%20HERE.txt) · [All downloads](https://github.com/K5HDM/OpenD74/releases/tag/v1.06) · [Wiki](https://github.com/K5HDM/OpenD74/wiki)

OpenD74 adds P25 Phase 1, YSF, NXDN and DMR to the Kenwood TH-D74A. OpenD74 CPS v1.06.1 for Windows includes the matching v1.06 firmware installer, a four-row P25 keyloader, a receiver lab and microSD tools. The TH-D75 is supported for memory import only.

> **Experimental firmware and unsigned Windows software.** Back up the radio and entire card first. Keep your previous installer for rollback. A flash can erase settings or leave a radio unusable. Use only where authorized.

## Install v1.06

1. Set Menu 654 to Off. Close other radio software and use a charged battery and a reliable USB data cable.
2. Open CPS and select **Firmware → Prepare v1.06**. Select your original [Kenwood TH-D74 V1.11 updater](https://www.kenwood.com/i/products/info/amateur/thd74_update_e.html) EXE or ZIP. The stock updater is not included.
3. Wait for both local checks to pass. Follow the installer through both stages. Never unplug the radio during a write.
4. Restart normally. Check **Menu 991 → v1.06**, confirm **TX CLR** and verify your memories. Each installation creates a new pairing. Re-enroll any saved test keys, including A and B.

If Menu 991 already shows v1.06, open the matching CPS and skip the flash.

## What's new in v1.06

- **P25 Auto RX** gives a confirmed call priority over YSF processing on the same band. The receiver also discards pending speech after a source change, incomplete start or queue overflow.
- **YSF DN** checks damaged end frames. Soft remains the default. Enhanced is experimental and can lose frames on some signals. Hold and release **#/PF2** in single-band Home, then press **Right → 5 → # → ENT** to cycle modes. Tap **0** to restore Soft.
- **Detector A/B** shows peak level, DC offset, samples at the limits and a cumulative DSP timing counter. From **#/PF2**, press **5 → 0**, then **✱** four times. RX and TX gain, EQ and transmit settings are unchanged.
- **Tools → Receiver lab** in CPS works with clear conventional P25 Phase 1, YSF DN, DMR and NXDN. Try a demo, analyze a local WAV or use USB detector audio. The [standalone receiver lab](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-v1.06-Receiver.html) runs on the PC.

## Four P25 key slots in CPS v1.06.1

Choose **Keyloader → Read slot status**. Enter each new Key ID and masked test key in its own row. Use **Review filled slots** for one confirmation or review a single row. Blank rows stay unchanged. CPS checks each write in sequence. If one fails, read the slots again before retrying. Previous writes may remain. Clear and remove actions are always reviewed individually.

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

## Recent 20 and recording

Hold and release **#/PF2** in single-band view, then press **Down → ENT**. Repeated calls on the same route share a row. Press **ENT** on a group to see individual calls, then **4** to play or stop a marked clip. The number in parentheses counts all turns, including calls without recordings.

Press **5** in Recent 20 to open recording settings. Use fixed P25 with Auto RX off and a writable card. Clip saving defaults to Off. Only eligible clear P25 group calls can be saved. Keep recordings and backups private.

## CPS tools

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
| [Windows CPS](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-CPS-v1.06.1-x64.exe) | Portable x64 app with the firmware installer |
| [CPS with source](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-CPS-v1.06.1-x64.zip) | App, source code, tests and build instructions |
| [Standalone installer](https://github.com/K5HDM/OpenD74/releases/download/v1.06/K5HDM-OpenD74-v1.06.zip) | Python installer, firmware patch and helpers |
| [Full firmware source](https://github.com/K5HDM/OpenD74/releases/download/v1.06/K5HDM-OpenD74-v1.06-full.zip) | Source, installer, build notes and test results |
| [Illustrated menu guide](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-v1.06-Guide.html) | Open locally for the PF2 menus and updated keyloader |
| [Receiver lab](https://github.com/K5HDM/OpenD74/releases/download/v1.06/OpenD74-v1.06-Receiver.html) | Standalone browser tool for receiver tests |
| [SHA-256 checksums](SHA256SUMS.txt) | Verify all six downloads |

## Verification and credits

All 56 offline CPS tests passed, including simulated four-slot updates and interrupted writes. The Windows package passed extraction and comparison of all 111 files. Firmware checks and limitations are in BUILD.md in the full firmware ZIP. Physical radio operation, USB programming and Windows launch still need testing for this release.

Based on [OpenD74 by cspencer49519 and contributors](https://github.com/cspencer49519/OpenD74). Firmware is distributed under [GPL v2 or later](LICENSE). The CPS ZIP contains its GPL v3 source and third-party notices. See each source package for credits and license terms. This is an independent community project.
