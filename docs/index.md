# Overview

The Harp [RFID Reader](articles/device.md) device identifies animals and objects carrying low-frequency RFID tags, and timestamps the moment each tag enters and leaves its reading area.

![Harp RFID Reader with the reader module mounted](./images/device-back-with-mounted-peripheral-.jpg){width=450}

Experiments with group-housed or freely moving animals often need to know which individual is at a given location, such as a nest box, a feeder or a tunnel. An RFID tag carried by each animal answers that question without video tracking or manual scoring. The RFID Reader device reports the identity of every detected tag as a timestamped event, and can respond to a detection on its own with a sound, a light or a digital output pulse.

With the RFID Reader device you get:

- Identification of 125 kHz EM4001-compatible tags in the form of glass capsules, buttons and cards, or of ISO 11785 animal tags with the ISO variant of the [reader module](articles/peripherals/reader-module.md).
- Timestamped events for both the arrival and the departure of a tag.
- An onboard buzzer and two LEDs that give configurable feedback on every detection.
- A digital output that the device pulses when any tag, or one of up to four specific tags, is detected, e.g. to open a door or trigger a reward for one animal only.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RfidReader](https://github.com/harp-tech/device.rfidreader) device repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

## Acknowledgments

Hardware and firmware design contributed by Filipe Carvalho (OEPS), and Bonsai interface by the [harp-tech](https://github.com/harp-tech) contributors.

[!INCLUDE [](includes/version-footer.md)]
