# Overview

The Harp [RFID Reader](articles/device.md) is a compact USB reader for 125 kHz RFID tags that identifies tagged animals or objects in behavioral experiments.

[placeholder - rfidreader-landing.svg]{width=800}

RFID tags let an experiment tell individuals apart without handling them. A glass capsule, button, or card tag carries a unique ID, and the RFID Reader reports that ID the moment the tag comes within range. This makes it possible to log which animal visited a location, or to deliver a different outcome to each individual.

The RFID Reader provides:

- Identification of individual animals or objects, with the unique ID of a tag reported when it enters and when it leaves the detection area.
- Immediate feedback on every detection, with an onboard buzzer and LEDs that can be adjusted or silenced from software.
- Direct triggering of external devices, with a TTL output that can pulse on every detection or only for selected tags.
- Hardware timestamping of every detection on the [Harp](https://harp-tech.org/articles/about.html) clock for alignment with other experimental data.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RFID Reader](https://github.com/harp-tech/device.rfidreader) repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

> [!WARNING]
> **TODO**: Confirm whether assembled units are available from the [Open Ephys store](https://open-ephys.org/harp), and add the store sentence if they are.

## Acknowledgments

> [!WARNING]
> **TODO**: List the contributors of the hardware design, firmware, Bonsai interface, and documentation.

[!INCLUDE [](./includes/version-footer.md)]
