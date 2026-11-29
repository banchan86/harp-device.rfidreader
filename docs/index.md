# Overview

The Harp [RFID Reader](articles/device.md) is a radio-frequency identification (RFID) tag reader for identifying individual animals or objects in behavioral experiments.

[placeholder - rfidreader-landing.svg]{width=800}

Experiments with group-housed animals or shared equipment need to know which individual is at a given location, and when. The RFID Reader detects passive RFID tags as they come close to its antenna, and reports the unique ID of each tag when it arrives and when it leaves. Because the tags are passive, they can be implanted or attached without batteries or wires.

The RFID Reader provides:

- Identification of individual animals or objects carrying 125 kHz tags in glass capsule, button, or card form, with an event when a tag arrives at the reader and another when it leaves.
- Immediate feedback on every detection, with an onboard buzzer, indicator LEDs, and a digital output that can pulse when any tag, or one of four selected tags, is detected.
- Hardware timestamping of every detection on the [Harp](https://harp-tech.org/articles/about.html) clock for alignment with other experimental data.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RFID Reader](https://github.com/harp-tech/device.rfidreader) repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

> [!WARNING]
> **TODO**: Confirm whether assembled units are available from the [Open Ephys store](https://open-ephys.org/harp), and add the store sentence if they are.

## Acknowledgments

Hardware and firmware design contributed by the Open Ephys Production Site (OEPS), and Bonsai interface by the harp-tech contributors.

> [!WARNING]
> **TODO**: Confirm the acknowledgments (hardware, firmware, Bonsai interface, testing, and documentation credits).

[!INCLUDE [](./includes/version-footer.md)]
