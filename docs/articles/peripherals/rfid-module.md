# RFID Module

The RFID module is the part of the RfidReader device that reads the tags. It is an ID-Innovations reader module with a built-in antenna that plugs into the sockets on the device, and it sends the ID of each tag it reads to the device. Refer to the [connections](../ports-connections.md?tabs=rfid-module#connections) article to mount the module and the [Detect tags](../detect-tags.md) article to use it in Bonsai.

![RFID module front](../../images/peripheral-front.jpg){width=300} ![RFID module back](../../images/peripheral-back.jpg){width=300}

*<small>Left: front of the ID-12LA module. Right: back of the module, with the two rows of pins.</small>*

## Key features

- Reader and antenna in a single module; no external antenna is needed.
- Plugs into the device sockets; no soldering needed.
- Two pin-compatible modules cover the two common tag standards.

> [!NOTE]
> Pick the module by the tags you need to read. A module reads only its own tag standard, so the ID-12LA does not read ISO 11785 tags and the ID-12LA-ISO does not read EM4001-compatible tags.

## Specs

| | ID-12LA | ID-12LA-ISO |
| - | ------- | ----------- |
| Supported tags | EM4001 or compatible | ISO 11785 FDX |
| Tag ID reported by the device | 40-bit tag number | 15-digit animal ID (country code and national ID) |
| Tag events | Arrival and departure | Arrival only |
| Read range | Up to 12 cm with a card tag | Up to 10.5 cm with a sensitive ear tag |
| Dimensions | 26.4 × 25.3 × 6 mm | 26.4 × 25.3 × 6 mm |

- Connector: 11 pins at a 2 mm pitch, in a row of five and a row of six
- Antenna: built into the module

> [!NOTE]
> The read ranges are the best-case figures from the module datasheets. The range you get depends on the size and orientation of the tag, and small tags such as glass capsules read at shorter distances.

The datasheets of both modules are in the [Assets](https://github.com/harp-tech/device.rfidreader/tree/main/Assets) folder of the device repository.

[!INCLUDE [](../../includes/version-footer.md)]
