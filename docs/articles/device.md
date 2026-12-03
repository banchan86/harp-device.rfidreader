---
title: Device
---

# RFID Reader

![Harp RFID Reader](../images/rfidreader.jpg){width=450}

## Key features

- Reads low-frequency RFID tags through a plug-in RFID module: 125 kHz EM4001 tags or 134.2 kHz ISO 11785 tags.
- Reports the tag ID with a hardware timestamp when a tag enters the detection area, and again when it leaves.
- Signals each detection with a buzzer and two LEDs, with configurable tone, duration, and blink period.
- A 5 V digital output can pulse on every detection to trigger external devices.
- Tag matching limits detection to up to four tag IDs, each with its own output pulse width.

## Specs

- Carrier frequency: 125 kHz or 134.2 kHz, set by the RFID module
- Supported tags: EM4001 and compatible (125 kHz), ISO 11785 (134.2 kHz)
- Tag ID: 64-bit unsigned integer
- Match tag IDs: 4
- Digital outputs: 1 (5 V logic)
- Output pulse width: 1–65534 ms
- Buzzer frequency: 200–15000 Hz
- Notification duration: 2–65535 ms
- Timestamp resolution: 32 µs
- Power supply: 5 V from USB
- Dimensions: 45 × 26.5 mm (PCB)
- Mounting holes: 4 holes of 2.6 mm diameter, 32 × 21 mm apart

> [!WARNING]
> **TODO**: Add the read range for each tag type (glass capsule, button, card) and each RFID module, measured on the device.

## RFID modules

The RFID Reader reads tags through a plug-in RFID module from ID Innovations, which holds the antenna and decodes the tag. The module fitted to the board sets which tags the device can read.

![RFID module](../images/device-rfidmodule.jpg){width=200}

| RFID module | Carrier frequency | Supported tags |
| ----------- | ----------------- | -------------- |
| ID-12LA | 125 kHz | EM4001 and compatible |
| ID-xxLA-ISO series | 134.2 kHz | ISO 11785 |

> [!WARNING]
> **TODO**: Confirm which ISO 11785 module models are supported and sold for the RFID Reader. The repository holds the ID-12LA-ISO datasheet, while reports from users mention a larger 38 × 40 mm module.

Tags are available in different shapes. Glass capsules, buttons, and cards are all compatible with the RFID Reader, provided that the tag type matches the RFID module.

![Compatible tag types](../images/accessory-compatible-tag-types.jpg){width=350}

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li>Replaced the USB connector with USB-C</li><li>Replaced obsolete components</li></ul> |
| 1.2 | <ul><li>Added the digital output</li></ul> |
| 1.1 | <ul><li>Did not include the digital output</li></ul> |

> [!WARNING]
> **TODO**: Confirm what changed in hardware v1.1 and v1.2. The only record in the repository is a firmware release note saying that the digital output is not available on v1.1.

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
