---
title: Device
---

# RFID Reader device

<!-- TODO: add a photo of the device here, e.g. ![Harp RFID Reader](../images/rfidreader-device.jpg){width=450} -->

## Key features

- Reads 125 kHz RFID tags and reports the tag ID when a tag enters and leaves the antenna field.
- Matches tags against up to four IDs stored on the device, so that only selected tags trigger a response.
- Hardware-timed pulses on the digital output when a tag is detected or on command.
- Buzzer and two LEDs for audible and visual confirmation of each detection.

## Specs

- RFID antenna module: 1 (ID-Innovations ID-12LA, plugged into the board)
- Carrier frequency: 125 kHz
- Supported tags: EM4001 or compatible
    - ISO 11785 (FDX) tags are supported when the board is fitted with the ID-12LA-ISO module
- Read range: Up to 12 cm with a card tag, according to the module datasheet. Smaller tags, such as glass capsules, read at a shorter distance
- Tag ID: 64-bit unsigned integer
    - EM4001 tags: the 40-bit tag ID
    - ISO 11785 tags: the 3-digit country code followed by the 12-digit national ID
- Tag matching: Up to 4 IDs
- Digital outputs: 1 (5 V) on the screw terminal
- Digital output pulse duration: 1–65534 ms
- Buzzer: 200–15000 Hz, 2–65535 ms duration
- Notification LEDs: 2 (red), one on each side of the board
    - 2–65535 ms duration
    - 2–65535 ms blink period
- Power supply: 5 V from the USB port
- Board dimensions: 45 × 26.5 mm, with 4 mounting holes (2.6 mm diameter) spaced 32 × 21 mm apart
- Timestamp resolution: 32 µs
- Synchronization: Not supported (the device has no Harp clock input)

## Compatible tags

![Compatible types of tags](../images/rfidreader-tags.jpg){width=350}

The RFID Reader device reads 125 kHz tags in button, glass capsule and card formats.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Changed USB connector from Mini-B to USB-C </li><li> Added ESD protection on the USB lines </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Initial version </li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> Clear the tag ID register after the tag leaves the detection zone </li></ul> |
| 1.2 | <ul><li> Fixed the decoding of ISO 11785 tag IDs </li></ul> |
| 1.1 | <ul><li> Added reading of ISO 11785 tags </li><li> Updated to Harp core 1.13 </li></ul> |
| 1.0 | <ul><li> Initial version </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
