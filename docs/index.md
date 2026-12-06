# Harp RFID Reader

The Harp RFID Reader identifies low-frequency RFID tags and reports every detection to the computer as a timestamped [Harp](https://harp-tech.org/) event. It is a small USB-powered board that carries a plug-in reader module with a built-in antenna, so it can be mounted wherever a tagged animal or object needs to be identified.

![Harp RFID Reader with the reader module mounted](images/device-back-with-mounted-peripheral-.jpg){width=420}

## Features

- Reads 125 kHz EM4001-compatible tags, such as glass capsules, buttons and cards.
- Reports the ID of a tag when it enters the antenna field, and again when it leaves.
- Signals detections with a buzzer and two LEDs. The tone, durations and blink rates are configurable, and each indicator can be switched off.
- Drives a 5 V digital output that can be pulsed on command, on every detection, or only when specific tags are detected.
- Filters detections on the device against up to four tag IDs.
- Works with [Bonsai](https://bonsai-rx.org/) through the `Harp.RfidReader` package.

## Where to go next

| If you want to | Read |
|-|-|
| Connect the device and see your first tag ID | [Getting started](articles/getting-started.md) |
| Find the connectors, LEDs and mounting holes | [Hardware overview](articles/hardware.md) |
| Check which tags work and how their IDs are reported | [Compatible tags](articles/tags.md) |
| Record when tags arrive and leave | [Detecting tags](articles/tag-detection.md) |
| Change or silence the buzzer and LEDs | [Notifications](articles/notifications.md) |
| Trigger other equipment from the screw terminal | [Digital output](articles/digital-output.md) |
| React only to specific tags | [Tag matching](articles/tag-matching.md) |
| Look up a register address, type or default value | [Registers](xref:Harp.RfidReader.Device) |

## Licensing

The code, designs, documentation and photos in the [device repository](https://github.com/harp-tech/device.rfidreader) are free to redistribute and modify under the terms of their licenses. Each subdirectory holds its own `LICENSE` file, and directories that mix hardware and software may hold more than one.
