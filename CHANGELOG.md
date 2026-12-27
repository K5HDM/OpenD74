# Changelog

## K5HDM OpenD74 v1.03 · 27 December 2026 · experimental

* Let the Kenwood announcement reach the speaker during fixed P25, YSF and NXDN receive when the digital mute would otherwise discard it. Menu 916 and the Power key work as before.
* Keep decoded calls and replay at their existing priority. Preserve gain, audio profiles, EQ, smoothing, leveler, replay format, modulation and microphone processing.
* Updated Menu 991, the programming header, the standalone Windows installer and version-specific helper checks. OpenD74-Studio v1.03 bundles the same patch and retains online updates for all six directories.
* Tested with simulated audio and device services. Physical radio confirmation is pending.

## K5HDM OpenD74 v1.02 · 26 December 2026

* Regrouped PF2 into Radio, Calls, Channels, Digital and Display. Added named Tools pages with selectable RX DSP, Receive tools and recording controls. Retained the three assigned soft keys and the number shortcuts for the matching menus. Home assignment now lives under Personal.
* Made the recording switch accessible from Recent 20 with 5, from Calls with ENT and from Tools with ENT. Show recording status on the menu. Clearing saved history now asks for confirmation. Audio files stay on the card.
* Split Receive tools into Receive, Levels and More. Tap # for the next page. Select levels with the arrows and ENT or use keys 5 through 8. Added # paging on Appearance and Field colors.
* Fixed Back from RX DSP, Receive tools, the hotspot dashboard, search results and the YSF room cache opened from Tools. Home recall and Swap talkgroup require ENT on those Tools rows.
* Updated Menu 991, portable Studio, the local installer, matching radio helpers, illustrated guide and emulator coverage. The DSP image is byte-identical to v1.01.

## K5HDM OpenD74 v1.01 · 26 December 2026 · private test

* Added opt-in microSD replay for identified clear group calls in fixed P25. Press 2 on Save Last Heard and 4 on a marked Recent 20 row or its details.
* Preserved instant replay and the v1.00 audio settings and signal processing. Incoming audio and PTT can interrupt local playback.
* Added file identity and CRC checks, rotating storage, readback validation and a fresh check on card changes. Studio leaves voice files out of backups.
* Recovered 7,168 bytes in the ARM program area by shrinking the reserved USB upload workspace. The existing upload packet size is unchanged.
* Updated the installer, Menu 991 and three radio helpers. Use the matching v1.01 Studio or scripts. Preserve older settings and both stages of the previous installer for rollback.

## K5HDM OpenD74 v1.00 · 26 December 2026

This refresh brings the v0.52 firmware to the public v1.00 release. The earlier v1.00 used v0.47. Both show v1.00 in Menu 991. Look for **Menu 686** and **Enhanced** on the P25 Leveler line to confirm this update.

- **P25 receive audio** adds Enhanced and Strong leveling alongside Off and Standard. Start with Enhanced. The P25 manual gain, per-memory trim and replay volume remain separate.
- **Receive tools** include a live level meter, two call snapshots, signal history, a bank overview, the last local transmit summary and up to 40 seconds of eligible clear P25 replay. Recent 20 adds channel, talkgroup and favorite-caller filters.
- **Soft ID** has a separate eight-character editor in Menu 686. Menu 651 still enables it. Clear the text to follow MY.
- **Auto RX** pauses competing decoders on the same band during confirmed P25 voice. The custom single-band display filters stray Kenwood mode-icon repaints.
- **OpenD74-Studio** keeps its portable Windows installer, programming tools, live display, card editor and stock recovery. The shared patch is also in both firmware ZIPs. Use the current Studio with UI51 settings.
- The DSP image matches v0.52 byte for byte. Only the programming header and Menu 991 version strings changed in the ARM image. Installation and audio tests were performed in software. Radio and Windows hardware validation is pending.

Back up the entire microSD card and your radio before updating. Reinstallation creates a new pairing. Keep the original V1.11 updater locally. See [START HERE](START%20HERE.txt) for installation and recovery.

## Development history

The entries below describe their original builds. Use the current release instructions above.

## K5HDM v0.52 · private test · 26 December 2026

See [START HERE](START%20HERE.txt) for the complete update and rollback procedure and [BUILD.md](BUILD.md) for measured results and test limits.

- From single-band home, hold **#/PF2**, release and press **Right → 5 → 1**. Press **Down** three times for **Leveler**. Use **ENT** or **Right** to advance and the star key to step back.
- **Off** and **Standard** preserve v0.51 Off and On. **Enhanced** gives up to ±9 dB of correction and **Strong** up to ±12 dB. Start with Enhanced, keeping the physical volume low. [Preview the menu](Screens/v52_enhanced.png).
- The new P25 profiles respond faster to loud voices, gradually raise quiet speech and return toward unity during pauses. They preserve the existing tone, optional smoothing, fade and peak protection.
- This setting is shared by P25 memories and VFO on both bands. Per-memory P25 speaker gain remains separate. Manual speaker controls, other digital mode profiles, FM and TX audio are unchanged.
- Existing settings files remain the same size. A prior On selection appears as Standard. Check Menu 677 after saving. Key 6 on the P25 DSP page restores the whole P25 profile to Global.

## K5HDM v0.51 · private test · 26 December 2026

Use [START HERE](START%20HERE.txt) for installation, rollback and the full shortcut guide. [Screens](Screens/) contains emulated LCD examples. The fixed-P25 speaker issue is still under investigation.

- Hold **#/PF2**, release it and press **Right → 6 → 9 → 1** for the live P25 meter. The footer distinguishes accepted settings from levels that reached live samples. Use **7** for global volume and **8** for P25 gain. **6** on Receive tools controls replay only.
- Replay now keeps up to 40 seconds. Receive tools also adds a four-bank overview, last local P25 TX summary, comparison of two call-quality snapshots, signal history and P25 gain per memory. Recent 20 can filter by channel, talkgroup and favorite caller.
- **Menu 686** sets up to eight characters of P25 Soft ID text. Clear the field to follow MY. Menu 651 still switches it on and off.
- Receive and transmit audio processing retain v0.50 behavior at the same settings. Radio testing is pending.

## K5HDM v0.50 · private test · 26 December 2026

Hold **#/PF2**, release it, press **Right**, then **6** for Receive tools. Press **8** to cycle live P25 gain through **+3 dB → +6 dB → 0 dB → +3 dB**. Start with the volume down. The header shows the current value.

- One radio-wide setting covers both bands, fixed P25 and Auto RX. The first run defaults to +3 dB, and 0 dB restores the previous level.
- Key 7 still controls global volume. Key 6 inside Receive tools controls replay. The extra gain is independent of both.
- During a call, changes ramp in gradually. A soft knee limits added gain on strong peaks.
- The existing UI46 and UI47 card files store the selection without changing file sizes. The v0.49 mode icon and Auto RX changes carry over.

![Emulated Receive tools screen at +3 dB](P25-RX-v050.png)

## K5HDM v0.49 · private test · 2026-12-26

- Auto RX temporarily suspends DMR, YSF, NXDN and D-STAR decoding on the band with confirmed P25 voice. The other band keeps its own receiver selection. The change leaves the selected mode and manual reply workflow intact.
- Filter the native 24 × 12 pixel mode icon on the active custom single-band home in Auto and fixed P25, including the case where the D-STAR popup counter remains set. Native screens regain control when the custom panel closes.
- Preserve v0.48 speaker levels, replay processing, smoothing, EQ, codec settings, TX timing and audio. No hotspot changes.
- Bench build only. Real-time DSP load, crackling, the physical LCD and USB installation still need hardware checks.

## K5HDM v0.48 · private test · 2026-12-25

- Filter the active band's native 24 by 12 pixel mode icon while the custom P25 home screen owns the display.
- For clear P25 group calls, sample the speaker reference during the first 20 ms after each voice frame and average eligible blocks over roughly 128 ms. Account for the selected live gain and raise the saved reference ceiling from 16 to 64. Explicitly use the P25 speaker scale on replay.
- Keep 65%, 100%, 125% and 150% and the UI47 card format. Start the first test at 65%. The selected level can carry over.
- Retain live voice processing, FM auto-detection, microphone gains, codecs and all other modes. The live crackling still needs a level-matched comparison on hardware.

## K5HDM v0.47 (2026-12-24)

- Menu 671 adds Harris Light and Harris Dark for single-band operation. Retain the four original themes, per-memory overrides and day/night schedule.
- Tools page 4 adds 12 recent memories, four named scan lists, favorite zones and keypad memory search.
- Tools page 5 adds offline YSF room search, optional Last Heard history, 32 per-memory P25 group overrides and zone or hotspot startup recall.
- UI47 uses an alternating card pair, retains previous formats and stores no voice samples. History starts off.
- Support checked RGB565 display capture for Studio 0.2.0. Preserve the older snapshot commands.
- Keep the installed DSP byte-identical to v0.46. No RX or TX audio changes. Main ARM space remaining is 4,128 bytes, with a separate 384 bytes in CAT.

## K5HDM v0.46 (2026-12-24)

- Name each of four hotspot banks. Keep all three existing slots and add NXDN and DMR per bank.
- Retain eight WiRES-X directory pages. Browse them quietly from Tools or the current WiRES-X session.
- Add a separate priority scan with hang time and temporary skips. Preserve native Kenwood scan.
- Attach per-call RX statistics to Recent 20. Edit up to 32 local P25, NXDN and DMR names from the keypad.
- Add an active-bank dashboard and three saveable operating profiles. Preserve audio and key settings across profile recall.
- Migrate new preferences to UI46 on first use. Retain prior UI40 files.
- Move 60 KiB of screenshot storage to a guarded range. Keep the 8 KiB USB buffer and complete 240 × 180 snapshot.
- Keep the entire v0.45 DSP image. Update Menu 991, installer and diagnostic utilities to v0.46.

## K5HDM v0.45 (2026-12-24)

- Add global live gain after the Kenwood volume stage and any decoded voice replacement. Retain the original volume commands and mute. Taper the boost on peaks above half scale and ramp setting changes over up to 64 ms during reception.
- Hold #/PF2, press Right and 6, then 7. The title displays Enhanced (+25%), High (+50%) or Stock. The default on upgrade is Enhanced.
- Keep P25 playback gain, smoothing and capture independent. Read v0.44 preferences and save the three settings in the existing UI40 payload. Protect the combined control word using the existing mailbox checksum.
- Keep the TX audio code, encoder objects and transmit gain tables unchanged. Retain the existing channel and RF settings.
- Update Menu 991, installer and diagnostic utilities. Correct the v0.44 PC Soft ID check that read the alias progress byte for both progress and active-call status.
- Test the amplifier command path in ARM emulation and the speaker transfer function numerically. No physical radio test.

## K5HDM v0.44 (2026-12-24)

- Default to Smooth On for P25 RX and 100% replay gain. Keep the smoothing toggle on key 5.
- Cycle P25 replay through 100%, 125%, 150% and 65% on key 6 in Receive tools. Display the two settings in the footer. Smooth mid-clip level changes without restarting the decoder or speaker task.
- Use a validated, separate replay-level field in the receive mailbox. Keep the existing gain capture limit, volume controls for other sources and playback interruption rules.
- Save both choices in the existing two UI40 preference bytes. Recognize an explicit v0.44 Off. Older and missing values use the new defaults.
- Preserve the other modes, live gain, TX audio and mic controls. Update Menu 991, installer, image label and utility signatures.
- Verify in software on both bands. A radio test is still needed for loudness, USB writing and live RF.

## K5HDM v0.43 (2026-12-24)

- Add P25 receive smoothing to key 5 in Receive tools. Off retains the v0.42 synthesis path. On continues the phase of unvoiced components across decoder frames. The choice is independent of Tone and Leveler.
- Save the switch in two reserved UI40 bytes. Legacy and invalid values default to Off. No change to the profile file size.
- Request idle speaker power through the V1.11 audio task for clear group replay. Wait for amplifier readiness before advancing the ring. Release on stop, timeout, call or transmit. Preserve the native source mask.
- Refresh the replay status on transitions. Show Opening, Stop, the stored duration and a volume check on timeout.
- Preserve TX audio, P25 and YSF gain tables, existing audio presets and non-P25 mode behavior. Update Menu 991, the installer label and diagnostic utility addresses for this build.
- Verify in software. Radio speaker behavior, perceived improvement, real-time hardware load, USB writing and live RF are untested.

## K5HDM v0.42 (2026-12-24)

- Keep up to 1,000 confirmed clear P25 group voice frames in a volatile ring. The separate SD WAV player stays available.
- Add a temporary received talkgroup lock on fixed P25 DV group channels. Start on All and reset on a tune or target change.
- Share the 16-entry discovery list across P25 NAC, YSF DG-ID, NXDN RAN and confirmed DMR color code. Preserve the existing NAC finder.
- Report decoder queue drops, underrun ticks, maximum internal output gap and repeats per receive session.
- Save the last confirmed WiRES-X room separately for each assigned bank. Press 8 to recall and ENT to send.
- Allow independent receive tone, buffer, loss fade and leveler choices for P25, DMR, YSF and NXDN. Inherit global choices on upgrade.
- Show an experimental receive offset estimate on P25, YSF and supported DMR signals alongside raw RSSI and live P25 FER.
- Remove the POCSAG receiver, page handling, pager log and Menu 995. Preserve other fields of the legacy settings word and all later menu numbers.
- Retain v0.41 microphone processing, transmit gains, codec objects, USB capacity and key workflow. Use the v0.42 utilities with this build.

## K5HDM v0.41 (2026-12-24)

- Keep clean P25 link control on the early path. On a suspect read, collect the remaining parity and verify the corrected message.
- Add optional adaptive buffering, attenuation during erased frames, receive leveling and tone profiles to the shared digital RX vocoder.
- Bound the endpoint in the AMBE and IMBE receive harmonic interpolators. Preserve the separate TX codec objects.
- Feed quantized confidence to YSF header, FR and V/D2 data decoding with selectable hard decisions.
- Add token-matched WiRES-X download progress and error indicators. Show DSP counters and peak times in Diagnostics.
- Store RX choices in UI40. Continue to support existing channel overrides, Menu 659 and the same card files.

## K5HDM v0.40 (2026-12-24)

- Return to Room Results after valid directory replies in PF1. Cancel on user interruption or channel change. Keep stock paging admission and explicit link confirmation.
- Add 20 editable room favorites and the last 10 distinct confirmed rooms. Expand Menu 664 and support return to selection from confirmation.
- Add four banks of three checked MR assignments. Add two editable P25 swap destinations and per-MR receive profile selection in single-band mode.
- Add 48-sample raw RSSI and live P25 frame error histories. Keep absent receive data blank.
- Add four-row WiRES-X actions, numbered shortcuts, page jumps, focus restoration, APX White highlights and selective LCD updates. Retain native Kenwood input screens.
- Pack font tables and logo losslessly. Save alternating UI40 files with legacy import. Keep DSP, TX audio and existing RX defaults unchanged.

## K5HDM v0.39 (2026-12-24)

- Add two P25 AES-256 key slots, a separate TX selection, and automatic or pinned receive. The native P25 menu gains 657, 658 and 659. The global switch stays at 654.
- Restore two independently paired card records, reject duplicate KIDs on enrollment and show slot status in the USB tool. Earlier records do not migrate.
- Add optional receive-only speech shaping and a 40 ms startup buffer for IMBE. Keep Stock as default and both TX gain tables byte-identical.
- Rebuild ARM and DSP together. Update the USB utilities and add tests for both receiver contexts, controls, audio timing and card behavior. Bench simulation only.

## K5HDM v0.38 (2026-12-24)

- Select an NXDN group with ENT. Show TG* for a temporary change. Keep the programmed RAN and the channel record. The # key opens NX Users when no digits are present.
- Use ENT on a displayed Auto RX call to match the mode and supported settings. Press it again to restore the previous TX. A new caller never retargets a selected reply.
- Start PF1 with the WiRES-X logo and put Enter Room ID second. Menu 660 uses the same order in text. Remove hard-coded room buttons. Retain normal entry, paging and saved Favorites.
- Reuse the idle UI29 readback buffer during serialization. Keep the write snapshot separate for retries. The main ARM area has 856 bytes free. The separate debug CAT area has 2,188.
- Retain the v0.37 DSP, audio controls, UI29 format, database files and 8 KiB USB buffer. Verification uses simulation. A hardware test is pending.

## K5HDM v0.37 (2026-12-24)

- Add NXDN user and group lookups, numeric fallback, Auto RX, dual-band callsigns, Recent 20 details and contact fields for the CSV log.
- Include NXTGS.DB and its editable CSV. NXDN.py imports a personal RadioID NXDN file or downloads it on the PC.
- Open NXDN directories from PF2 with 7. ENT switches between two read-only lists. Five digits jump to an ID.
- Reorder PF2 into Radio, Channels, Digital and Options. Keep existing shortcuts and return focus.
- Retain the v0.36 DSP image, audio, USB transfer size, UI29 files and existing P25, DMR and YSF databases.
- The main ARM area has 672 bytes free. Testing used software emulation and a mocked download.


## K5HDM v0.36 (2026-12-24)

- Single-band PF1 goes directly to group Quick TG or the selected WIRES-X editor. The three programmable keys open their assigned lists in one press.
- Show the page number and mode keys on all four Radio menu pages. Restore the parent row after Tools and nested display changes.
- Bound Digital subgroup scrolling and protect the custom top bar from a separate stock clock refresh.
- Preserve v0.35 paging controls, the audio settings, DSP image and UI29 layout. The main ARM area has 2,416 bytes available.


## K5HDM v0.35 (2026-12-24)

- Correct the WIRES-X band comparison. Read Kenwood's operating selection independently of radio-task message processing.
- Check the selection before publishing the directory command and again before timed TX. Reject a missing, invalid or mismatched selection.
- Retain the v0.34 timer, key handling, PTT checks, audio and DSP. The main ARM area has 2,976 bytes free.


## K5HDM v0.34 (2026-12-24)

- Let the PF1 panel return from 660 or 663 before a Next or Previous directory request. Use one short UI timer and revalidate the channel, key state and directory.
- Show specific transmit refusal messages for the WIRES-X panel. Retain the existing RF checks, initial PF1 timing, confirmation steps and manual PTT outside the panel.
- Keep the DSP and audio controls unchanged. The primary ARM area has 3,040 bytes free.


## K5HDM v0.33 (2026-12-24)

- Send a single Previous page directory request on ENT release in PF1, including filtered searches. Keep manual paging outside the panel.
- Add America-Link 32592 and MRN 10432 with name and ID confirmation in the PF1 panel.
- Show the actual NAC on live P25 calls and restore the saved filter display at call end.
- Toggle counts and last call start time for the 16 recent frequency and NAC pairs.
- Apply a temporary Quick TG from a selected TG activity entry without keying or rewriting a memory.
- Keep v0.32 audio and the DSP unchanged. Leave 4,008 bytes free in the primary ARM region.


## K5HDM v0.32 (2026-12-24)

- Show zone names without the generated Z00–Z29 prefix on the single-band home screen. Leave an unnamed zone blank.
- Keep the numbers in Menu 673, the memory number on the status bar and all saved group assignments.
- Retain the v0.31 DSP, audio controls and WIRES-X behavior.
- Leave 4,912 bytes free in the primary ARM area.


## K5HDM v0.31 (2026-12-24)

- Tap ENT on Next page in the PF1 WIRES-X panel to send one timed YSF request after key release. Confirm other actions as before.
- Show the returned range and page number, keep Browse rooms selected and label the end of the list.
- Apply APX White to the single-band home screen, PF1 panel and radio tools. Retain the native menus and other palettes.
- Keep the v0.30 DSP, audio controls, UI29 profiles, hotspot memories and NAC history.


## K5HDM v0.30 (2026-12-24)

- Recall three linked hotspot memories with their native zones.
- Keep 16 recent P25 frequency and NAC pairs in RAM and count calls.
- Share frozen list storage and free 2,048 bytes before new features.
- The home screen keeps the v0.29 layout and colors. The numbered keys below appear only on memories you have linked.
- Keep the v0.29 DSP and audio settings.

## K5HDM v0.29 (2026-12-23)

- Use larger single-band type across modes, status fields and custom panels.
- Add shared Home MR recall, 10200 and 10202 Quick TG swap, per-mode keys
  and individual layout choices for 1,000 memory numbers.
- Sort the local P25 activity list by recency, received airtime or calls.
- Import UI28 records into a new pair of UI29 files on first save.
- Keep the v0.28 audio path, DSP, USB cache size and original PC version reply.

## K5HDM v0.28 (2026-12-23)

- Browse P25TGS.DB and set a temporary Quick TG without keying the radio.
- Add a 20-call mixed digital history alongside the existing P25 history.
- Show received D-STAR suffix, routing and slow-data text on valid calls.
- Hold per-call signal peaks and summarize P25 activity for up to 128 groups.
- Highlight 16 caller IDs or callsigns and save six independent display colors.
- Add a one-touch Auto RX shortcut to the single-band soft key strip.
- Migrate legacy settings to UI28 with alternating copies. Keep UI26 for rollback.
- Reduce the USB upload cache to 8 KiB, retaining the full screenshot buffer.
- Preserve the v0.27 DSP and audio settings.

## K5HDM v0.27 (2026-12-23)

- Improve type on the custom single-band screens with five native bitmap sizes,
  four coverage levels, consistent digit widths and fitting for longer lines.
- Separate the power badge from the battery range. Display DV, FM or NFM
  beside AUTO until a caller is identified. Keep the current theme and layout.
- Keep v0.26 receiver selection, UI26 profiles, channel data and DSP image.
- Refresh version strings and the matching USB check utilities.
- Correct an old free-space figure in START HERE. See verification/NOTES.txt.

## K5HDM v0.26 (2026-12-23)

- Add optional single-band Digital Auto RX for each memory and both VFOs.
- Show received mode, caller and codes alongside the programmed TX mode.
- Recognize Kenwood D-STAR DV header events and update diagnostics.
- In Auto, open RX NAC and color code and suspend P25 TX NAC learning.
- Import prior card settings. Save UI26 separately. Keep v0.25 DSP and gains.

## K5HDM v0.25 (2026-12-23)

- Add four MR lists, temporary skips, NAC discovery and digital diagnostics.
- Add SD YSF directory, player shortcuts, optional card splash and display customizations.
- Preserve the v0.24 DSP and audio controls. Read legacy preferences and save UI25 records.

## K5HDM v0.24 (2026-12-23)

- Add a separate P25 TG directory, channel info, last memory per group, 16 cross-zone favorites and a three-key strip.
- Add display controls for primary text, secondary text, shortcut placement and accent. Render the WIRES-X wordmark on the PF1 panel.
- Import legacy UI21 preferences without overwriting them. Retain the v0.23 DSP and audio settings.

## K5HDM v0.23 (2026-12-23)

- Add a single-band YSF connection screen and one timed status query on release after a long 9/PF1 press. Preserve the dual-band manual shortcut.
- Add on-screen confirmation for room actions, node and room reporting, missing replies and mismatched IDs. Disable simulated ZK PF1 and ENT on the YSF home screen.
- Extend Menu 666 with -21, -24 and -27 dB, retaining the existing P25 range and YSF data signaling.

## K5HDM v0.22 (2026-12-23)

- Display the P25 callsign and first name during reception and on Last Heard. Wrap long pairs on single-band screens and use spare space in dual-band mode.
- Give the received Soft ID priority. Suppress the first name on a conflicting callsign and handle late card replies.
- Add a Name row in Menu 653 before Reply. Keep the compact 20-entry list and the existing USERS.DB format.
- Retain the v0.21 DSP and UI settings format.

## K5HDM v0.21 (2026-12-23)

- Add 30 named zones based on Kenwood memory groups and a programmable three-slot menu on long #/PF2.
- Add 12 editable Quick TG entries and an explicit Reply TG row in Call Details.
- Show live FER, large caller ID, differing RX/TX groups and battery ranges.
- Save favorites, shortcut assignments and two display preferences to microSD.
- Preserve 20-call history, PF1, the power badge, the compressed logo and the v0.20 DSP.
- No talk permit tone.


## K5HDM v0.20 (2026-12-23)

- Show the selected band power in all four custom single-band themes.
- Pack the startup image losslessly. The main ARM region gains 67,174 bytes net.
- Align Menu 991, updater header, installer, editor and diagnostic tools with v0.20.
- Keep the Kenwood V1.11 PC response and the v.17 DSP.

## Upstream history


Versions are shown on the radio in **Menu → Configuration → System → 991 Version**. Flash both images (DSP and ARM) when
you update: see [Flash](README.md#flash).

## Codeplug editor hotfix: Windows (2026-12-18)

The firmware is still V0.07b.

- **The editor now finds the radio on Windows.** It looked only for macOS and Linux port names, so on Windows it always
  said "No radio found". Now it finds the radio by its USB ID, the same way `install.py` does, on every system.
  Start it on Windows with `.venv\Scripts\python editor\editor.py`.
- If another program (MCP-D74, a terminal) has the port open on Windows, the editor now says so.

## Codeplug editor: the whole codeplug (2026-12-18)

The firmware is still V0.07b. This is the editor on your computer (`make editor`).

- **Everything the radio stores, not just channels:** scan limits, the priority and call channels, group names, every
  menu setting by its menu number, your MY callsigns and TX messages, the D-STAR callsign list and repeater list, DTMF
  and EchoLink memories, APRS phrases and status texts, and the FM radio memories. See
  [Codeplug editor](README.md#codeplug-editor).
- **Safer writes.** Settings share storage with values the radio changes by itself, so the editor writes only the bytes
  you changed. It checks the repeater and callsign lists before every write, because the radio would empty or erase a
  list with broken links.
- Tested on a TH-D74A: one change of each kind written, then read back and checked on the radio's own screens.
- The settings and memory layout found for it: [research/settings_map.md](research/settings_map.md),
  [research/codeplug_map.md](research/codeplug_map.md).

## V0.07b (2026-12-18)

### Added
- **Standalone APRS digipeater, as on the TH-D75** (issue #5): Digipeat(MyCall), UIcheck, UIdigipeat with up to four
  aliases, UIflood with ID / NOID / First substitution, and UItrace, in APRS menu 590–598. It follows the D75's rules and
  order, keeps a duplicate check, and sends through the stock APRS transmitter. See
  [APRS digipeater](README.md#aprs-digipeater). Tested on the air with UIdigipeat, UItrace and the duplicate check;
  the rest by host tests.

### Fixed
- **The flashing tool could pick a programming key the radio ignores.** Some images can't be sent with every key. The
  tool then fell back to a key the radio acknowledges but then ignores, so the flash stopped with "no answer" before
  anything was erased. It now uses only the three keys that work, and `make` checks every image it builds.

### Tools
- `tools/aprs_gen.py` and `tools/aprs_demod.py`: make APRS test packets for a HackRF or a sound card, and decode
  captures.
- `tools/dstar_rf.py`: decodes a D-STAR key-up from a HackRF capture (header, checksum, voice frame sync).

The digipeater starts with every function off.

## Installer (2026-12-17)

The firmware is still V0.06b.

- **Installer** (`python3 install.py`): give it Kenwood's V1.11 updater and it guides you through the whole installation. No
  compilers needed. `--stock` puts Kenwood's firmware back.
- The flashing tool tries again when the radio misses the first command, and says what to do if it can't connect.

## V0.06b (2026-12-17)

### Check this before you update
- **The radio now respects DMR color codes.** Earlier versions played any color code and always transmitted on 1. If your
  repeater or hotspot uses another code, set it (menu 992 or the channel name), or the radio will stay silent on it.
- **Set your DMR ID** in menu 993 if you have not. The radio no longer transmits DMR without one. Earlier versions fell back
  to a test ID that was built in, so calls from a radio without an ID went out under someone else's.
- **Set menu 112 Mic Sensitivity to Medium** if you had turned it up for DMR, YSF or NXDN. These modes used to be sent
  6 dB too quiet.

### Added
- **DMR color code**, 0 to 15: menu 992 for the whole radio, or `CC7` in a memory name for one channel. `TS1` / `TS2` in
  the name sets the timeslot. The UR line shows the code when it is not 1.
- **Codeplug editor** (`make editor`): reads the radio over USB, edits channels of every mode with their own fields,
  backs up, writes and checks them. See [Codeplug editor](README.md#codeplug-editor).
- **MMDVM terminal mode for YSF, P25, DMR and NXDN**, besides D-STAR. YSF and P25 are tested with parrots. DMR and NXDN
  are not tested yet.

### Fixed
- **Voice levels.** DMR, YSF and NXDN are transmitted 6 dB louder, at the level of the microphone. Received voice in these
  modes was about 17 dB too loud and clipped, because one gain term came out wrong on the DSP; it is now clean, and about as
  loud as FM over the air and as D-STAR in terminal mode.
- **DMR calls in single-band mode** woke the hotspot but never sent the call.
- **Freezes during terminal-mode key-ups**, most likely. Seen in test builds: the serial task's stack was too small, and
  sending to a slow host could block. No freeze in about 30 key-ups since.
- Typing 999 in the menu opens Reset again, not P25 NAC.

### Known issues
- The display may stay dark when you key up in terminal mode in the new modes.
- Keep menu 617 FM Auto Det. on DV on, or received digital voice can be silent.

## V0.05b (2026-12-14)
- **MMDVM hotspot mode** (menu 997), as the TH-D75's DV Gateway hotspot: the radio is the RF side of a D-STAR hotspot.

## V0.04b (2026-12-13)
- **MMDVM terminal mode** for D-STAR (menu 997), as the TH-D75's Reflector Terminal Mode, over USB and Bluetooth, with the
  transmitter off.

## V0.03b (2026-12-13)
- **Dual D-STAR receive**: both bands decode D-STAR at the same time, as the TH-D75.

## V0.02b (2026-12-13)
- **P25 Phase 1** receive and transmit, with group and unit calls.
- Menu 998 P25 NAC, automatic or fixed.
- **DMR walks the repeater** with one PTT press, with talk-permit and deny beeps. Menu 997 chooses duplex or simplex.
- **Automatic digital TX trim** (menu 996).
- Stock beeps are heard on digital channels, and the display stays lit while transmitting.

## V0.01b (2026-12-12)
- First public version: DMR, YSF, NXDN48 and M17 receive and transmit, POCSAG pager receive, caller ID, per-channel
  receive modes, UR-field targets, SD-card names and logs, power-on logo, flashing tool.
