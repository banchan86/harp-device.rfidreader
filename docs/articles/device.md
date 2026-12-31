---
title: Device
---

# RFID Reader

![Harp RFID Reader](../images/rfidreader.jpg){width=450}

## Key features

- Reads low-frequency passive RFID tags through a plug-in RFID module.
- Reports the tag ID with a hardware timestamp when a tag enters the detection area, and again when it leaves.
- Signals each detection with a buzzer and two LEDs, with configurable tone, duration, and blink period.
- Send digital output pulse on every detection to trigger external devices.
- Filter tag detection by matching tag IDs.

## Specs

- Supported tags: EM4001 and compatible (125 kHz) or ISO 11785 (134.2 kHz), set by the [RFID module](#rfid-modules)
- Tag ID: 64-bit unsigned integer
- Maximum number of tag ID to match: 4
- Inbound detection latency: tens of milliseconds (see [timing notes](./errors.md#timing-notes))
- Outbound detection latency: ~ 1 s (see [timing notes](./errors.md#timing-notes))
- Digital outputs: 1 (5 V logic)
- Output pulse width: 1–65534 ms
- Buzzer frequency: 200–15000 Hz
- Notification duration: 2–65535 ms
- Power supply: 5 V from USB
- Dimensions: 45 × 26.5 mm (PCB)
- Mounting holes: 4 holes of 2.6 mm diameter, 32 × 21 mm apart
- Timestamp resolution: 32 µs

## RFID tags

Implantable glass capsules, buttons, and cards are all compatible with the RFID Reader, provided that the tag type matches the RFID module.

![Compatible tag types](../images/accessory-compatible-tag-types.jpg){width=350}

## RFID modules

The RFID Reader reads tags through a plug-in RFID module from ID Innovations, which holds the antenna and decodes the tag. The module fitted to the board sets which type of tags the device can read, as well as the range of the detection.

![RFID module](../images/device-rfidmodule.jpg){width=200}

These are the compatible RFID modules:

| RFID module | Tag type and operating frequency | Footprint | Minimum implant length | Range |
| ----------- | ------------------------- | --------- | ---------------------- | ----- |
| ID-12LA | EM4001, 125 kHz | 25 × 26 mm | 12 mm | 3 cm |
| ID-20LA | EM4001, 125 kHz | 38 × 40 mm | 12 mm | 4 cm |
| ID-12LA-ISO | ISO 11785, 134.2 kHz | 25 × 26 mm | 8–9 mm | 2 cm |
| ID-20LA-ISO | ISO 11785, 134.2 kHz | 38 × 40 mm | 8–9 mm | 3 cm |

> [!NOTE]
> The range figures apply to glass capsule tags with the minimum implant length. Larger implants, button and card tags hold a larger antenna coil, so they can be read from further away.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.2 | <ul><li>Added the digital output</li></ul> |
| 1.1 | <ul><li>Initial version</li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li>Updated the Harp core to v1.15</li></ul> |
| 1.3 | <ul><li>Cleared the tag register when the tag leaves the detection zone</li></ul> |
| 1.2 | <ul><li>Fixed ID reading for ISO tags</li></ul> |
| 1.1 | <ul><li>Added reading of ISO 11785 (134.2 kHz) tags</li><li>Updated the Harp core to v1.13</li></ul> |
| 1.0 | <ul><li>Updated the Harp core to v1.12</li></ul> |
| 0.2 | <ul><li>Added control of the digital output</li></ul> |
| 0.1 | <ul><li>Initial version</li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
