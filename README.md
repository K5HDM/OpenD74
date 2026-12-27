# K5HDM OpenD74 v1.03

**[Download OpenD74-Studio for Windows x64](https://github.com/K5HDM/OpenD74/releases/download/v1.03/OpenD74-Studio-v1.03-x64.exe)** · [Studio with source](https://github.com/K5HDM/OpenD74/releases/download/v1.03/OpenD74-Studio-v1.03-x64.zip) · [Installation and recovery](https://github.com/K5HDM/OpenD74/blob/main/START%20HERE.txt) · [All downloads](https://github.com/K5HDM/OpenD74/releases/tag/v1.03)

OpenD74 v1.03 targets missing voice guidance on **fixed P25, YSF and NXDN** memories on the Kenwood TH-D74A. The Windows app contains the same firmware patch as the standalone installer. If Menu 991 already shows OpenD74 v1.03, open the new Studio without reflashing.

## Check voice guidance

Leave **Menu 916 on Manual**. With Auto RX off and the channel quiet, briefly tap Power. Listen for the normal Kenwood announcement and the return to quiet receive. Active decoded calls and replay keep their existing priority. RX and TX gain, EQ, smoothing and leveler settings carry over.

## Update talkgroups and caller names

1. Connect the microSD. In Studio, select the drive under **microSD** and choose **Read card** before staging changes.
2. Click **Update online**. Select any combination of P25, NXDN and DMR talkgroups, WIRES-X rooms, shared P25/DMR caller IDs and NXDN caller IDs. To preserve local group and room labels, select **Keep current talkgroup and room names**.
3. Choose **Download preview**, review the counts and select **Stage selected**.
4. Check the drive and pending edits under **microSD**. Choose **Write card**, wait for verification, safely eject and restart the D74.

Studio downloads from Pi-Star and RadioID on demand. Caller lists are for personal use. Keep card backups private. The release contains no RadioID caller files.

The portable EXE includes Python, the installer and the v1.03 patch. Supply your own [Kenwood TH-D74 V1.11 updater](https://www.kenwood.com/i/products/info/amateur/thd74_update_e.html). Keep the original ZIP or EXE closed while Studio uses it.

| Calls | Receive levels | Recent 20 |
| :---: | :---: | :---: |
| ![Calls with P25 recording enabled](PF2-Calls.png) | ![Adjustable receive levels](PF2-Levels.png) | ![Recent 20 with a recorded call](PF2-Replay.png) |

These screens come from the firmware renderer with simulated calls. [Download the searchable PF2 guide with all 18 screens](https://github.com/K5HDM/OpenD74/releases/download/v1.03/OpenD74-v1.03-Guide.html) and open it locally.

## Find a menu

From single-band Home, hold and release **#/PF2**. Tap **#** to turn the page. Use **Up/Down** to select a row, **ENT** to open it and **Left** to return. Boxed numbers are keypad shortcuts. **Right** opens Tools from any Radio page. The three programmable soft keys keep their assignments.

| From the first PF2 page | Press |
| --- | --- |
| Recording settings | **Right → ENT** |
| Recent 20 | **Down → ENT**. Select a row marked **P25 >** and press **4** to play or stop. Press **5** for recording settings. |
| Replay the latest eligible P25 call from RAM | **Right → 6 → 1** |
| Receive levels | **Right → 6 → #**. Use **5** for smoothing, **6** for replay volume, **7** for RX volume and **8** for P25 gain. |
| P25 Leveler | **Right → 5 → 1 → Down × 3**. Use **ENT** to change the setting. |
| Live P25 level meter | **Right → 6 → 9 → 1** |
| Channel favorites and scan lists | Tap **#** twice |
| Display layouts, appearance and field colors | Tap **#** four times |

### Save and replay calls

With a writable microSD card, use single-band DV, fixed P25 and Auto RX off. In **P25 recording**, press **2** if clips are Off. Check that both switches show On, then check Menu 677. New eligible calls appear in Recent 20 after saving. Live RX and PTT take priority.

The list is shared across modes. It holds up to 20 entries, each with up to the last 40 seconds of an eligible clear, identified P25 group call. Other calls can occupy rows without clips. Saving is off by default. Record only with permission. The card stores unencrypted audio and IDs. Clearing history asks for confirmation and leaves files on the card. See [START HERE](START%20HERE.txt) for removal and rollback instructions.

## Installation

**Experimental firmware and unsigned Windows software.** A failed update may erase settings or leave the radio unusable. Read the [installation and recovery instructions](START%20HERE.txt) first. Try **Open sample** in Studio to explore the editor offline.

1. Back up the radio and the entire microSD card with the previous version. Keep your previous installer for rollback. Set Menu 654 to Off if available. Each installation creates a new pairing for saved test keys.
2. Fully charge the battery, close other COM software and connect the normally powered TH-D74A by direct USB. Set Menu 980 to **COM + AF/IF Output**.
3. In Studio, choose **Firmware → Prepare v1.03**, select the original Kenwood updater and check the target before starting installation. The stock recovery option restores Kenwood V1.11.
4. Follow both programming stages. When prompted, switch off, hold **PTT + 1** and power on. Release when programming mode appears. Keep USB and power connected during writes.
5. After both stages, restart normally. Confirm **Menu 991 → v1.03**, Menu 654 Off and TX CLR. Check your channel, shift and ID before use. Start with the volume down.

Use authorized frequencies, power levels and modes. The expanded transmit profile from prior builds remains present. Leave encryption off on amateur channels and hotspots. Keep backups private.

## Downloads and source

| Package | Contents |
| --- | --- |
| [Studio EXE](https://github.com/K5HDM/OpenD74/releases/download/v1.03/OpenD74-Studio-v1.03-x64.exe) | Portable installer and programming software for Windows x64 |
| [Studio ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.03/OpenD74-Studio-v1.03-x64.zip) | Same EXE, Studio source, tests, licenses and build instructions |
| [Full firmware ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.03/K5HDM-OpenD74-v1.03-full.zip) | Firmware source, patch, command-line installer, editor, directories and verification logs |
| [Compact firmware ZIP](https://github.com/K5HDM/OpenD74/releases/download/v1.03/K5HDM-OpenD74-v1.03.zip) | Command-line installer, patch and utilities |
| [SHA-256 checksums](https://github.com/K5HDM/OpenD74/releases/download/v1.03/SHA256SUMS.txt) | File hashes for the five packages and guides |

Studio includes LCD mirroring, memory editing, CSV import, card settings, selective TH-D74/TH-D75 memory import and optional GitHub release checks. TH-D75 support is for importing memories only. Use matching v1.03 firmware for live programming.

| Harris Light | Harris Dark |
| :---: | :---: |
| ![Harris Light](Harris-Light.png) | ![Harris Dark](Harris-Dark.png) |

**Menu 671** includes Harris Light and Dark, Amber, Green, Blue and APX White. **Menu 686** edits P25 Soft ID text. Enable it in **Menu 651**.

## Verification and credits

A clean rebuild reproduced the firmware patch. The updated speaker mute logic passed simulated prompt and call comparisons against v1.02. Offline tests covered installer preparation, stock recovery, the compiled menu renderer and replay with simulated card data. Windows launch, physical USB writes, real card performance and on-air operation still need hardware testing.

[Changelog](CHANGELOG.md) · [Previous v1.02 release](https://github.com/K5HDM/OpenD74/releases/tag/v1.02)

This independent K5HDM build is based on [OpenD74 by cspencer49519 and contributors](https://github.com/cspencer49519/OpenD74). The full firmware archive includes the original source, acknowledgments and licenses. OpenD74 is distributed under [GPL v2 or later](LICENSE). The Studio ZIP includes its GPL v3 source and third-party notices in `Source/app/NOTICES.txt`.
