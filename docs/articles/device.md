---
title: Device
---

# RfidReader device

![Harp RfidReader](../images/device-front.jpg){width=450}

## Key features

- Reports the ID of an RFID tag when it enters the antenna field, and when it leaves.
- Plug-in [RFID module](./peripherals/rfid-module.md) with a built-in antenna, for EM4001-compatible or ISO 11785 tags.
- Matching of up to four tag IDs on the device.
- Hardware-timed digital output pulse on tag detection.
- Buzzer and LED notifications with configurable tone, duration and blink period.

## Specs

- RFID module: 1 socket for an ID-Innovations [ID-12LA or ID-12LA-ISO](./peripherals/rfid-module.md)
- Supported tags: EM4001 or compatible (ID-12LA), or ISO 11785 FDX (ID-12LA-ISO)
- Carrier frequency: 125 kHz nominal (ID-12LA)
- Tag events: arrival with both modules, departure with the ID-12LA only
- Tag ID matching: up to 4 IDs
- Digital outputs: 1 (5 V logic) on the **OUT0** screw terminal
- Digital output pulse duration: 1–65534 ms
- Buzzer: 200–15000 Hz, duration from 2 ms
- Notification LEDs: 2 (one on each side of the board), blink period and duration from 2 ms
- Power: 5 V from the USB port
- Timestamp resolution: 32 µs
- Synchronization: none, the device has no Harp clock input
- Dimensions: 45 × 26.5 mm, 11.2 mm tall above the board with the RFID module mounted
- Mounting: 4 holes of 2.6 mm diameter on a 32 × 21 mm grid

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Changed USB connector to USB-C </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Initial version </li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> Clear the tag ID register after the tag leaves the detection zone </li></ul> |
| 1.2 | <ul><li> Fixed the decoding of ISO 11785 tag IDs </li></ul> |
| 1.1 | <ul><li> Added support for ISO 11785 tags </li><li> Updated to Harp core 1.13 </li></ul> |
| 1.0 | <ul><li> Initial version </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
