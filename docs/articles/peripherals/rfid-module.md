# RFID module

The ID-12LA is an RFID reader module from ID Innovations that plugs into the socket of the RfidReader device. It contains the antenna and the circuitry that reads the tag, and passes the tag ID to the device. Refer to the [connections](../ports-connections.md?tabs=rfid-module#connections) article to mount the module and the [Detect tags](../detect-tags.md) article to use it in Bonsai.

![RFID module front](../../images/peripheral-front.jpg){width=350} ![RFID module back](../../images/peripheral-back.jpg){width=350}

*<small>Left: labelled face of the ID-12LA. Right: pin side of the ID-12LA.</small>*

## Key features

- Integrated antenna, with no external coil to wind or tune.
- Plugs into the pin sockets of the RfidReader device (no soldering required!)
- Signals when a tag is in range, which the device uses to report tags entering and leaving the detection area.
- Available as an ISO variant (ID-12LA-ISO) for reading animal identification tags.

> [!NOTE]
> Pick the module by the type of [tag](./rfid-tags.md) you need to read. The two variants fit the same socket, but each one reads only its own tag format.

## Specs

| | ID-12LA | ID-12LA-ISO |
| - | ------- | ----------- |
| Tag format | EM4001 or compatible | ISO 11785 FDX-B |
| Carrier frequency | 125 kHz | 134.2 kHz |
| Tag encoding | Manchester, 64-bit | Bi-phase, 128-bit |
| Read range (module datasheet, at 5 V) | Up to 12 cm with a card-sized tag | Up to 10.5 cm with a sensitive ear tag |
| Tag ID reported by the device | 40-bit number | 15-digit number (country code and national ID) |
| [Inbound detection](../detect-tags.md#visualize-inbound-detections) events | Yes | Yes |
| [Outbound detection](../detect-tags.md#visualize-outbound-detections) events | Yes | No |
| Dimensions | 26 x 25 x 6 mm | 26.5 x 25 x 6 mm |

The datasheets of the [ID-12LA](https://github.com/harp-tech/device.rfidreader/blob/main/Assets/ID-12LA.pdf) and the [ID-12LA-ISO](https://github.com/harp-tech/device.rfidreader/blob/main/Assets/ID-12LA-ISO.pdf) are available in the device repository.

> [!NOTE]
> The ID-12LA-ISO does not read ISO 11784/11785 tags that use HDX modulation.

[!INCLUDE [](../../includes/version-footer.md)]
