# Tags

RFID tags are passive transponders that carry a unique ID. A tag has no battery: it is powered by the field of the [RFID module](../peripherals/rfid-module.md) while it is in range, and answers with its ID. Refer to the [connections](../ports-connections.md?tabs=tag#connections) article to present a tag to the device and the [Detect tags](../detect-tags.md) article to read its ID in Bonsai.

![Compatible tag types](../../images/accessory-compatible-tag-types.jpg){width=450}

*<small>Compatible tag types: button (top left), glass capsule (top center) and card (bottom).</small>*

## Key features

- Glass capsules, buttons and cards are all supported.
- No battery or wiring; the tag is powered by the reader.
- Each tag carries its own ID, so several tags can be told apart with one device.

## Specs

- Tag standard: must match the RFID module mounted on the device

| Tag standard | RFID module | Tag ID reported by the device |
| ------------ | ----------- | ----------------------------- |
| EM4001 or compatible | ID-12LA | 40-bit tag number |
| ISO 11785 FDX | ID-12LA-ISO | 15-digit animal ID (country code and national ID) |

> [!NOTE]
> The ID-12LA-ISO module reads ISO 11785 FDX tags. It does not read tags that use HDX modulation.

The [Interpret tag IDs](../detect-tags.md#interpret-tag-ids) section describes how the ID of each tag standard appears in Bonsai.

[!INCLUDE [](../../includes/version-footer.md)]
