# OpenD74 v0.46 for the Kenwood TH-D74A

**[Download D74v046-full.zip](https://github.com/K5HDM/OpenD74/releases/download/v0.46/D74v046-full.zip)** · [Complete offline guide](https://github.com/K5HDM/OpenD74/raw/refs/heads/main/OpenD74-v0.46-Complete-Guide.html) · [Installation and recovery](START%20HERE.txt) · [Changelog](CHANGELOG.md)

This experimental K5HDM build runs on Kenwood V1.11. The full ZIP contains the installer, firmware patch, source code, codeplug editor, lookup databases, illustrated guides and verification logs. The original Kenwood updater is required separately.

## Before you flash

Flashing can erase settings or leave the radio unusable. Read [START HERE.txt](START%20HERE.txt) first. Set Menu 654 to **Off** and back up the radio and microSD settings. Keep the previous installer folder for recovery.

1. Download **D74v046-full.zip** from [Releases](https://github.com/K5HDM/OpenD74/releases/tag/v0.46). If you downloaded the repository ZIP, extract the full ZIP inside it as well.
2. Extract the full package into a fresh folder. Put your own `TH-D74_V111_e.exe` next to `install.py`.
3. In that folder, run `py install.py --check` on Windows. This prepares the images without writing to the radio.
4. Confirm that the installer reports **v0.46** and **The firmware is ready.** Follow the two installation stages in [START HERE.txt](START%20HERE.txt), then verify **v0.46** in Menu 991.

The offline guide is a searchable manual. Download the HTML file and open it in a browser. The working codeplug editor is in the full ZIP.

## What changed in v0.46

From the single-band home screen, hold **#/PF2** to open Radio. Press **Right** for Tools.

| Feature | Shortcut |
| --- | --- |
| Four named banks for P25, YSF, D-STAR, NXDN and DMR | Tools → 1 |
| Active bank dashboard | Tools → 7 |
| Three operating profiles | Tools → 8 |
| Up to 32 local caller names | Tools → 9 |
| Eight cached WiRES-X pages without a link check | Tools → # → # → 0 on YSF DV |
| Priority scan | Radio → 4 → 7 |
| Signal and error details for a call | Recent 20 → select call → ENT → Right |

The v0.45 DSP image and RX and TX audio are unchanged. Keep the volume low for your first check. See [the changelog](CHANGELOG.md) for changes to display memory and saved settings.

## Verification

The release package passed the offline installer check. The generated ARM and DSP images matched the packaged checksums. The ZIP includes software test logs under `verification/v046/`. Physical radio operation, Windows USB flashing and live RF performance remain unverified for this build.

SHA-256 for `D74v046-full.zip`

```text
b7ff82f67f5872089c7573a1c70026b3c80902ca2e10e8f8309db16679a1d9ff
```

## Credits and licensing

K5HDM's build is based on [OpenD74 by cspencer49519 and contributors](https://github.com/cspencer49519/OpenD74). OpenD74 is distributed under [GPL v2 or later](LICENSE). The full archive includes the original project notes, acknowledgments and third-party license notices. This is an independent community project.
