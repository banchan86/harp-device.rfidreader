---
title: Device
---

# RfidReader device

![Harp RfidReader front](../images/device-front.jpg){width=350} ![Harp RfidReader back](../images/device-back.jpg){width=350}

*<small>Left: side with the buzzer and digital output. Right: side with the RFID module socket.</small>*

## Key features

- Socket for a plug-in [RFID module](./peripherals/rfid-module.md) with an integrated antenna.
- Events for tags entering and leaving the detection area.
- Onboard buzzer and 2 LEDs that signal each detection.
- Hardware-timed pulses on the digital output, triggered by a command or by a tag detection.
- On-device matching of up to 4 tag IDs.

## Specs

- RFID module socket: 1 (2 mm pitch pin sockets)
    - For the [ID-12LA or ID-12LA-ISO](./peripherals/rfid-module.md) module
- Supported tags:
    - EM4001 or compatible, 125 kHz (with the ID-12LA module)
    - ISO 11785 FDX-B (with the ID-12LA-ISO module)
- Read range: Up to 12 cm for card-sized tags (ID-12LA module datasheet value at 5 V), shorter for smaller tags such as glass capsules
- Tag ID: 64-bit unsigned integer
- Match IDs: 4
- Digital outputs: 1 (5 V logic) on the **OUT0** connector
- Digital output pulse duration: 1–65534 ms
- Buzzer: 1 (200–15000 Hz, notification duration from 2 ms)
- Notification LEDs: 2 (notification duration from 2 ms, blink period from 2 ms)
- Power supply: 5 V from the USB connector
- Timestamp resolution: 32 µs
- Synchronization clock input: None

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Changed USB connector to USB-C </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Added the digital output </li></ul> |
| 1.1 | <ul><li> Initial version </li></ul> |

The PCB design files and mechanical dimensions are available in the [hardware](https://github.com/harp-tech/device.rfidreader/tree/main/Hardware) folder of the device repository.

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> Clear the tag register when the tag leaves the detection area </li></ul> |
| 1.2 | <ul><li> Fixed the ID reading of ISO tags </li></ul> |
| 1.1 | <ul><li> Added support for ISO 11785 tags </li></ul> |
| 1.0 | <ul><li> Updated to Harp core 1.12 </li></ul> |
| 0.2 | <ul><li> Added control of the digital output </li><li> Added the ability to turn the LEDs off </li></ul> |
| 0.1 | <ul><li> Initial version </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
