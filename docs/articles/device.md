---
title: Device
---

# RFID Reader

[placeholder - rfidreader-pcb.jpg]{width=450}

## Key features

- Reads 125 kHz RFID tags (EM4001 or compatible) in glass capsule, button, and card form.
- Reports the tag ID as a timestamped event when a tag enters the range of the reader, and again when it leaves.
- A buzzer and two LEDs signal each detection, with configurable duration, tone, and blink period.
- A digital output can be set from the computer, or pulsed when any tag, or one of four selected tags, is detected.

![Compatible tags](../images/compatible-tags.jpg){width=350}

## Specs

- Carrier frequency: 125 kHz
- Tag format: EM4001 or compatible
- Selectable tag IDs for matching: 4
- Digital outputs: 1 (5 V logic)
- Digital output pulse width: 1–65534 ms
- Notification duration: 2–65535 ms
- Buzzer frequency: 200–15000 Hz
- Power and communication: USB-C
- Board dimensions: 45 × 26.5 mm
- Timestamp resolution: 32 µs

> [!WARNING]
> **TODO**: Verify the read range for each tag type (glass capsule, button, card) and add it to the specs.

> [!WARNING]
> **TODO**: The firmware also decodes ISO 11785 tags since v1.1. Confirm which reader module is fitted to the board for these tags, and whether both tag formats should be listed in the specs.

> [!WARNING]
> **TODO**: Verify the maximum current the digital output can supply.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li>Replaced the USB connector with USB-C</li><li>Replaced obsolete components</li></ul> |
| 1.2 | <ul><li>Added the digital output</li></ul> |
| 1.1 | <ul><li>First version with a firmware release</li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li>Updated to Harp core 1.15</li></ul> |
| 1.3 | <ul><li>Cleared the tag ID register when the tag leaves the detection zone</li></ul> |
| 1.2 | <ul><li>Fixed ID reading for ISO tags</li></ul> |
| 1.1 | <ul><li>Added reading of ISO 11785 tags</li><li>Updated to Harp core 1.13</li></ul> |
| 1.0 | <ul><li>Updated to Harp core 1.12</li></ul> |
| 0.2 | <ul><li>Added control of the digital output</li></ul> |
| 0.1 | <ul><li>Initial version</li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
