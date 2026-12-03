# Overview

The Harp [RfidReader](articles/device.md) device is an RFID tag reader for identifying tagged animals and objects in behavioral neuroscience experiments.

![Harp RfidReader with the RFID module mounted](./images/device-back-with-mounted-peripheral-.jpg){width=450}

Experiments with group-housed or freely moving animals often need to know which individual is at a feeder, a tunnel or a nose poke, and when it arrived and left. Reading an RFID tag answers the first question, but the reading still has to be aligned to the rest of the experiment. The RfidReader device reads the tag and reports each detection as an event timestamped on the device's hardware clock, through the same interface used for every other Harp device.

With the RfidReader device you get:

- Identification of 125 kHz tags in glass capsule, button and card formats, or of ISO 11785 animal tags with the ISO variant of the [RFID module](articles/peripherals/rfid-module.md).
- Separate events for a tag entering and leaving the detection area of the reader.
- An onboard buzzer and two LEDs that signal each detection, with configurable tone, duration and blink period.
- A digital output that can be pulsed on any detection, or only when one of up to four selected tags is detected, to trigger external devices without any software in the loop.
- Hardware timestamping of every event, following the [Harp](https://harp-tech.org/articles/about.html) protocol.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RfidReader](https://github.com/harp-tech/device.rfidreader) device repository. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

## Acknowledgments

Hardware and firmware developed by Filipe Carvalho, and Bonsai interface by the harp-tech contributors.

[!INCLUDE [](includes/version-footer.md)]
