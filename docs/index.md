# Overview

The Harp [RfidReader](articles/device.md) device identifies animals and objects that carry RFID tags, and timestamps the moment each tag is detected.

![Harp RfidReader with the RFID module mounted](./images/device-back-with-mounted-peripheral-.jpg){width=450}

Experiments with group-housed or freely moving animals often need to know which individual is at a given place, such as a nest entrance, a feeder or a tunnel. The RfidReader device reads the ID of a passive low-frequency RFID tag when it comes within range of the antenna, reports it on the hardware clock, and can react to the detection on its own.

With the RfidReader device you get:

- The ID of each tag at the moment it enters the antenna field, and again when it leaves.
- Support for EM4001-compatible tags and ISO 11785 animal tags, in glass capsule, button and card form, by swapping the plug-in [RFID module](./articles/peripherals/rfid-module.md).
- Matching of up to four tag IDs on the device, so that it responds only to the tags you choose.
- A 5 V digital output that pulses when a tag is detected, for triggering other equipment without a round trip through the computer.
- A buzzer and two LEDs that signal each detection, with configurable tone, duration and blink period.
- Hardware timestamping of every event following the [Harp](https://harp-tech.org/articles/about.html) protocol.
- [Bonsai](https://bonsai-rx.org/) integration for flexible experiment acquisition and control.

## Getting a device

Build your own using the hardware design files in the [RfidReader](https://github.com/harp-tech/device.rfidreader) device repository. The RFID module is an off-the-shelf part from ID-Innovations that plugs into the device. Once you have a device, follow the "Getting started" section to [set up the device](./articles/ports-connections.md) and install the [software](./articles/installation.md).

## Acknowledgments

Hardware design and firmware contributed by Filipe Carvalho, and Bonsai interface by harp-tech and Contributors.

[!INCLUDE [](includes/version-footer.md)]
