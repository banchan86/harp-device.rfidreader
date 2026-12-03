# Overview

The Harp [RFID Reader](articles/device.md) is a compact radio-frequency identification reader that reports which tagged animal or object is at a location, and when, for researchers running behavioral experiments.

[placeholder - rfidreader-landing.svg]{width=800}

Many behavioral experiments need to know which individual is where: which animal entered a nest box, a tunnel, or a feeder, and for how long it stayed. The RFID Reader identifies low-frequency RFID tags, including implantable glass capsules, without contact, and timestamps every detection on the device itself so that identity can be aligned with the rest of the experimental data.

The RFID Reader provides:

- Contactless identification of individual animals or objects, with support for glass capsule, button, and card tags.
- Immediate feedback on every detection, with a buzzer, two LEDs, and a digital output that can trigger external devices without any software in the loop.
- Hardware timestamping of every detection on the [Harp](https://harp-tech.org/articles/about.html) device clock for alignment of experimental data.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Assembled units are available from the [Open Ephys store](https://open-ephys.org/harp), or build your own using the hardware design files in the [RfidReader](https://github.com/harp-tech/device.rfidreader) repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

## Acknowledgments

> [!WARNING]
> **TODO**: Confirm the contributors to credit for the hardware design, firmware, Bonsai interface, testing, and documentation, then replace this alert with the acknowledgments sentence.

[!INCLUDE [](./includes/version-footer.md)]
