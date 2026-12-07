---
title: Device
---

# RFID Reader device

![RFID Reader device, component side](../images/device-front.jpg){width=350} ![RFID Reader device, reader module side](../images/device-back.jpg){width=350}

*<small>Left: side with the screw terminal, buzzer and **STATE** LED. Right: side with the USB connector and the reader module socket. The photos show hardware v1.2.</small>*

## Key features

- Socket for a [reader module](./peripherals/reader-module.md) with an integrated antenna.
- Timestamped events when a tag enters and when it leaves the reading area.
- Buzzer and two LEDs for feedback on detections, each with configurable timing.
- Hardware-timed pulses on the digital output, triggered on demand, by any tag, or by up to four specific tags.
- Powered from USB.

## Specs

- Reader module: 1 (socketed), ID-Innovations ID-12LA or ID-12LA-ISO
- Supported tags:
    - EM4001 or compatible (125 kHz) with the ID-12LA [reader module](./peripherals/reader-module.md)
    - ISO 11785 FDX with the ID-12LA-ISO [reader module](./peripherals/reader-module.md)
- Read range: Depends on the type and size of the [tag](./peripherals/tags.md) (up to 12 cm for cards, according to the ID-12LA datasheet)
- Tag ID: Reported as a 64-bit unsigned integer
- Tag matching: Up to 4 tag IDs
- Digital outputs: 1 (5 V) on the screw terminal
- Digital output pulse duration: 1–65534 ms
- Buzzer: 200–15000 Hz, on for 2–65535 ms
- Notification LEDs: 2 (one on each side of the board), on for 2–65535 ms with a blink period of 2–65535 ms
- Power supply: 5 V from USB
- Harp clock synchronization: Not supported, the device has no clock input
- Dimensions: 45 × 26.5 mm, with four 2.6 mm mounting holes on a 32 × 21 mm pattern

The [mechanical drawing](https://github.com/harp-tech/device.rfidreader/tree/main/Hardware/Mechanical) in the device repository has the complete dimensions, including the height of the reader module and the screw terminal.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Changed USB connector to USB-C </li><li> Added ESD protection for the USB lines </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Earliest version covered by this documentation </li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> The tag ID is cleared after the tag leaves the reading area </li></ul> |
| 1.2 | <ul><li> Fixed the ID reported for ISO 11785 tags </li></ul> |
| 1.1 | <ul><li> Added support for ISO 11785 tags </li><li> Updated to Harp core 1.13 </li></ul> |
| 1.0 | <ul><li> First stable release </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
