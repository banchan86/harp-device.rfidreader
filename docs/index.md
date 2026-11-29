# Overview

The Harp [RFID Reader](articles/device.md) device reads 125 kHz RFID tags and reports the ID of each tag with a hardware timestamp, for identifying tagged animals or objects in behavioral neuroscience experiments.

![Harp RFID Reader landing image](./images/rfidreader-landing.svg)

Experiments with several tagged animals often need to know which animal is at a feeder, a doorway or a nose poke, and when it arrived. The RFID Reader device reads the tag as soon as it enters the antenna field, sends its ID to the computer, and can respond on its own with a digital output pulse, a tone and a light, without waiting for software.

With the RFID Reader device you get:

- Reading of 125 kHz tags in glass capsule, button and card formats.
- Events for the moment a tag enters the antenna field and the moment it leaves.
- Tag matching on the device, to respond only to up to four selected tags and ignore all others.
- A digital output with hardware-timed pulses to trigger external devices when a tag is detected.
- A buzzer and two LEDs that confirm each detection, with configurable tone, duration and blink period.
- Hardware timestamping of every detection.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RFID Reader](https://github.com/harp-tech/device.rfidreader) device repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

## Acknowledgments

Hardware and firmware design contributed by Filipe Carvalho (OEPS), and Bonsai interface by the [harp-tech](https://github.com/harp-tech) contributors.

[!INCLUDE [](includes/version-footer.md)]
