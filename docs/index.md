# Overview

The Harp [RFID Reader](articles/device.md) is a compact reader for 125 kHz RFID tags that reports which tag is at the reader, and when, for experiments that need to identify individual animals or objects.

[placeholder - rfidreader-landing.svg]{width=800}

Many experiments depend on knowing which animal is at a given place and time: at a feeder, at the entrance of a nest box, or in front of a behavior rig. The RFID Reader reads the tag an animal carries as it comes into range, reports its ID with a hardware timestamp, and can respond on its own with a sound, a light, or a digital pulse.

The RFID Reader provides:

- Identification of tagged animals or objects with common 125 kHz glass capsule, button, and card tags, with one event when a tag arrives at the reader and another when it leaves.
- Immediate feedback on every detection, with a configurable buzzer and LEDs, and a digital output to trigger an external device for every tag or only for selected tag IDs.
- Hardware timestamping of every detection for alignment with other experimental data.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Assembled units are available from the [Open Ephys store](https://open-ephys.org/harp), or build your own using the hardware design files in the [RFID Reader](https://github.com/harp-tech/device.rfidreader) repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

> [!WARNING]
> **TODO**: Confirm that the RFID Reader is available from the Open Ephys store.

## Acknowledgments

> [!WARNING]
> **TODO**: Add the acknowledgments for the hardware design, firmware, Bonsai interface, testing, and documentation of the RFID Reader. The contributors could not be established from the repository.

[!INCLUDE [](./includes/version-footer.md)]
