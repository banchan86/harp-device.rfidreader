# Harp RFID Reader

The Harp RFID Reader identifies low-frequency RFID tags, such as implantable glass capsules, buttons and cards, and reports every detection to the computer as a timestamped [Harp](https://harp-tech.org/) event. It is built around a plug-in ID-12LA reader module with an integrated antenna, so the whole reader fits on a 45 × 26.5 mm board that is powered and controlled through USB.

![Harp RFID Reader with the ID-12LA module mounted](images/device-back-with-mounted-peripheral-.jpg){width=400}

## Features

- Reads 125 kHz EM4001-compatible tags with the ID-12LA module, or ISO 11785 FDX tags with the ID-12LA-ISO module.
- Sends a timestamped event with the tag ID when a tag enters the antenna field, and another when it leaves.
- Matches tags against up to four IDs on the device, so that only the tags you are interested in are reported.
- Has a 5 V digital output that can be pulsed automatically when a tag is detected, or controlled from software.
- Has a buzzer and two LEDs that signal each detection, all of which can be configured or turned off.

## Where to start

| If you want to | Read |
|-|-|
| Identify the connectors and indicators, or mount the RFID module | [Hardware](articles/hardware.md) |
| Connect the device and read your first tag in Bonsai | [Getting started](articles/getting-started.md) |
| Understand the detection events and the format of the tag IDs | [Detecting tags](articles/tag-detection.md) |
| Report only specific tags | [Matching tag IDs](articles/tag-matching.md) |
| Signal detections to other equipment | [Digital output](articles/digital-output.md) |
| Change or silence the buzzer and LEDs | [Buzzer and LEDs](articles/notifications.md) |
| Look up a register or the C# API | [Reference](reference/index.md) |

## Licensing

The code, designs, documentation and photos in the [device repository](https://github.com/harp-tech/device.rfidreader) are free: you can redistribute and modify them under the terms of the license that applies to each part. Each subdirectory of the repository contains a `LICENSE` file, or a set of them where it holds both hardware and software.
