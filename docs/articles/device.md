---
title: Device
---

# RFID Reader

![Harp RFID Reader](../images/device-pcb.jpg){width=450}

*<small>Render of the top and bottom sides of the board. The RFID module that plugs into the top side is not shown.</small>*

## Key features

- Reads 125 kHz EM4001-compatible RFID tags, such as glass capsules, buttons, and cards, with an ID-12LA reader module and its built-in antenna.
- Reports the ID of a tag with a hardware timestamp when the tag enters the range of the antenna, and again when it leaves.
- Buzzer and LED notifications on each detection, with configurable tone, duration, and blink period.
- Digital output that can be pulsed on every detection, or only for up to four selected tag IDs.

![Compatible types of tags](../images/device-compatibletags.jpg){width=350}

> [!NOTE]
> The firmware also decodes ISO 11785 (FDX-B) tags when an ID-12LA-ISO reader module is fitted in place of the ID-12LA. Their ID is reported as the three-digit country code followed by the twelve-digit national ID.

> [!WARNING]
> **TODO**: Confirm whether the RFID Reader is offered with the ID-12LA-ISO module, and how a user tells the two variants apart.

## Specs

- Carrier frequency: 125 kHz
- Tag format: EM4001 or compatible
- Tag ID length: 40 bits
- Digital outputs: 1 (5 V logic)
- Output pulse width: 1–65534 ms
- Buzzer frequency: 200 Hz–15 kHz
- Notification duration: 2–65535 ms
- Timestamp resolution: 32 µs
- Power supply: 5 V over USB
- Board dimensions: 45 × 26.5 mm
- Mounting holes: 4 × 2.6 mm, 32 × 21 mm apart

> [!WARNING]
> **TODO**: Add the read range measured on the device. The ID-12LA datasheet gives up to 12 cm with a card at a 5 V supply, but the board supplies the module from its own regulator and the range depends on the tag type.

## Hardware

| Version | Notes |
| ------- | ----- |
| 1.3 | <ul><li> Replaced the Mini-B connector with USB-C </li><li> Replaced obsolete components </li></ul> |
| 1.2 | <ul><li> Added the digital output </li><li> Corrected the state and detection LED lines and increased the LED resistors </li></ul> |
| 1.1 | <ul><li> Added three capacitors </li><li> Made minor PCB corrections </li></ul> |
| 1.0 | <ul><li> Initial version </li></ul> |

## Firmware

| Version | Notes |
| ------- | ----- |
| 1.4 | <ul><li> Updated to Harp core 1.15 </li></ul> |
| 1.3 | <ul><li> Cleared the tag register when the tag leaves the detection zone </li></ul> |
| 1.2 | <ul><li> Fixed ID reading for ISO tags </li></ul> |
| 1.1 | <ul><li> Added the ability to read ISO 11785 tags </li><li> Updated to Harp core 1.13 </li></ul> |
| 1.0 | <ul><li> Updated to Harp core 1.12 </li></ul> |
| 0.2 | <ul><li> Added the ability to control the digital output </li></ul> |
| 0.1 | <ul><li> Initial version </li></ul> |

[!INCLUDE [](../includes/version-footer.md)]
