# Reader module

The reader module is the part of the RFID Reader device that energizes and reads the [tags](./tags.md). It is an ID-Innovations module with an integrated antenna that plugs into the socket on the device and sends the ID of each tag it reads to the device. Refer to the [connections](../ports-connections.md?tabs=reader-module#connections) article to mount the module and the [Detect tags](../detect-tags.md) article to use it in Bonsai.

![Reader module, top](../../images/peripheral-front.jpg){width=350} ![Reader module, pins](../../images/peripheral-back.jpg){width=350}

*<small>Left: top face of the ID-12LA module. Right: bottom face with the two rows of pins.</small>*

## Key features

- Integrated antenna; no external antenna or tuning needed.
- Two pin-compatible variants for the two families of tags supported by the device.
- Plugs into the device socket; no soldering needed.

## Specs

The device supports two variants of the module. Choose the variant by the type of tag you need to read.

| | ID-12LA | ID-12LA-ISO |
| - | ------- | ----------- |
| Supported tags | EM4001 or compatible (125 kHz) | ISO 11785 FDX |
| Read range (from the datasheet) | Up to 12 cm with cards | Up to 10.5 cm with ear tags |
| Tag ID reported by the device | 40-bit tag number | Country code followed by the national ID |
| Events reported by the device | [Inbound](../detect-tags.md#visualize-inbound-detections) and [outbound](../detect-tags.md#visualize-outbound-detections) detections | [Inbound](../detect-tags.md#visualize-inbound-detections) detections only |
| Dimensions | 26.4 × 25.3 × 6 mm | 26.4 × 25.3 × 6 mm |

> [!NOTE]
> The ID-12LA-ISO module reads FDX tags only. It does not read tags that use HDX modulation.

The datasheets of both modules are available in the [Assets](https://github.com/harp-tech/device.rfidreader/tree/main/Assets) folder of the device repository.

## Compatibility

| Module | Compatible firmware | Notes |
| ------ | ------------------- | ----- |
| ID-12LA | ≥ 1.0 | |
| ID-12LA-ISO | ≥ 1.2 | <ul><li> Support for ISO 11785 tags was added in v1.1 </li><li> The reported ID was fixed in v1.2 </li></ul> |

[!INCLUDE [](../../includes/version-footer.md)]
