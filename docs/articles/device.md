---
title: Device
---

# RFID Reader

[placeholder - rfidreader.jpg]{width=450}

## Key features

- Reads 125 kHz RFID tags in glass capsule, button, and card formats.
- Reports the tag ID with a hardware timestamp when a tag enters the detection area and when it leaves it.
- Onboard buzzer and two detection LEDs with adjustable duration, tone frequency, and blink period.
- One digital output that can pulse on every detection, on up to four selected tags, or on command.

![Compatible tag types](../images/device-compatibletags.jpg){width=450}

## Specs

- RFID module: ID-12LA
- Carrier frequency: 125 kHz
- Tag format: EM4001 or compatible
- Digital outputs: 1 (5 V logic)
- Digital output pulse width: 1–65534 ms
- Buzzer frequency: 200–15000 Hz
- Power supply: USB
- Timestamp resolution: 32 µs

> [!WARNING]
> **TODO**: Verify the read range for each tag type. The ID-12LA datasheet gives up to 12 cm for a card at a 5 V supply, but the board powers the module at 4.2 V and smaller tags read at shorter distances.

> [!NOTE]
> The firmware also decodes ISO 11784/5 tags (134 kHz) when the ID-12LA-ISO module is fitted in place of the ID-12LA.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Replaced the USB Mini-B connector with USB-C </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Added the digital output </li></ul> |
| 1.1 | <ul><li> Initial version </li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> Cleared the tag register when the tag leaves the detection zone </li></ul> |
| 1.2 | <ul><li> Fixed ID reading for ISO tags </li></ul> |
| 1.1 | <ul><li> Added ability to read ISO (134 kHz) tags </li><li> Updated to Harp core 1.13 </li></ul> |
| 1.0 | <ul><li> Updated to Harp core 1.12 </li></ul> |
| 0.2 | <ul><li> Added ability to control the digital output </li></ul> |
| 0.1 | <ul><li> Initial version </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
