# Harp RFID Reader

The Harp RFID Reader device identifies animals and objects carrying low-frequency RFID tags. It reports the ID of each tag that enters and leaves its reading area as a timestamped event, gives feedback on detections with a buzzer and two LEDs, and can pulse a digital output when a tag is detected.

![Harp RFID Reader](./images/device-back-with-mounted-peripheral-.jpg)

## Documentation

The [device documentation](https://harp-tech.org/device.rfidreader) covers the specifications, setting up the device, installing the software, examples for each feature, and the register reference.

## Software

The device can be used from [Bonsai](https://bonsai-rx.org/) through the `Harp.RfidReader` package. The [installation](https://harp-tech.org/device.rfidreader/articles/installation.html) page describes how to install it.

## Repository layout

- `device.yml` describes the registers of the device. The .NET interface is generated from it.
- `Firmware` holds the firmware of the device.
- `Hardware` holds the PCB and mechanical design files.
- `Interface` holds the .NET package for Bonsai.
- `Assets` holds the datasheets of the reader modules.
- `docs` holds the documentation site.

## Licensing

Each part of this repository is released under its own license. The `LICENSE` file in each folder lists the license that applies to it.
