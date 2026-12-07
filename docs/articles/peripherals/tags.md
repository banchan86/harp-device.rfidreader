# Tags

RFID tags are passive transponders that are powered by the field of the [reader module](./reader-module.md) and answer with a unique ID. No battery or wiring is needed, so a tag can be attached to or implanted in an animal, or fixed to an object. Refer to the [Detect tags](../detect-tags.md) article to read tags in Bonsai.

![Compatible tag types](../../images/accessory-compatible-tag-types.jpg){width=450}

*<small>Compatible tag types: button (top left), glass capsule (top center) and card (bottom).</small>*

## Key features

- Passive; powered by the reader module during the reading.
- Available as glass capsules, buttons and cards.
- Each tag carries a unique, read-only ID.

## Specs

The tag has to match the [reader module](./reader-module.md) fitted on the device:

| Reader module | Compatible tags | ID reported by the device | Example |
| ------------- | --------------- | ------------------------- | ------- |
| ID-12LA | EM4001 or compatible (125 kHz) | The 40-bit number stored in the tag | `210000537` |
| ID-12LA-ISO | ISO 11785 FDX | The country code followed by the 12-digit national ID | `977200010315148` |

> [!NOTE]
> The read range depends on the size of the antenna in the tag. Cards have the largest antenna and are typically read from the furthest distance, while small tags such as glass capsules have to pass closer to the reader module.

> [!TIP]
> The ID-12LA module reads the number of an EM4001 tag as 10 hexadecimal characters (e.g. `000C845A99`). The device reports the same number as an integer, so `000C845A99` is reported as `210000537`.

[!INCLUDE [](../../includes/version-footer.md)]
