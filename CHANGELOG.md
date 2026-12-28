# OpenD74 and CPS v1.05

## Firmware

- Retain P25 AES-256 slots A and B and add DES-OFB slots C and D for legacy interoperability.
- Select an outgoing slot in Menu 657. Menu 658 can follow the incoming algorithm and Key ID or stay on one slot. Menu 654 remains the global secure TX switch.
- Show the selected algorithm and slot, received slot and lock status. Save and restore slots independently on a paired microSD.
- Group repeat calls in Recent 20. Press ENT to see individual turns and 4 to play a recorded clip. Filter by recordings, caller or P25 exchange.
- Add caller details, a silent favorite badge, P25 and NXDN name search, interactive hotspot banks and per-mode soft keys.
- Preserve manual voice guidance and RX and TX audio settings. Re-enroll saved test keys after flashing.

## OpenD74 CPS for Windows x64

- Rename OpenD74 Studio to OpenD74 CPS and bundle the matching v1.05 installer.
- Add a four-slot keyloader, slot status, RX-only loading and independent card management.
- Play and export recordings, review activity, configure hotspots, assign talkgroups and preview online database updates.
- Pin local names, merge individual fields, edit channels in bulk, audit pending programming and configure mode-specific keys.

## Verification

The full firmware ZIP contains build instructions and test logs. The CPS ZIP contains its source, notices and automated tests. Hardware and Windows validation are pending.
