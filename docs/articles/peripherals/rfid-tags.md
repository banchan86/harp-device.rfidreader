# RFID tags

RFID tags are the passive transponders that the RfidReader device identifies. They have no battery: the tag is powered by the field of the [RFID module](./rfid-module.md) when it comes into range and answers with its ID. Refer to the [Detect tags](../detect-tags.md) article to read tags in Bonsai.

![Compatible tag types](../../images/accessory-compatible-tag-types.jpg){width=450}

*<small>Compatible tag formats: button (top left), glass capsule (top center) and card (bottom).</small>*

## Key features

- Glass capsules for tagging animals.
- Buttons for tagging objects such as cages, feeders or equipment.
- Cards for testing the setup by hand.

## Specs

The tag has to match the RFID module that is mounted on the device:

| RFID module | Compatible tags |
| ----------- | --------------- |
| ID-12LA     | EM4001 or compatible tags (125 kHz, read-only) |
| ID-12LA-ISO | ISO 11785 FDX-B tags, as used for animal identification |

> [!NOTE]
> The read range depends on the size of the tag antenna. Card-sized tags are read from the furthest distance, and small glass capsules need to pass close to the module.

## Tag IDs

The device reports the ID of a tag as a single 64-bit unsigned integer, which is displayed as a decimal number in Bonsai. How this number relates to the number printed on the tag or on its packaging depends on the tag format.

**EM4001 tags** - These tags carry a 40-bit number, which is reported in full. For example, a tag that carries the hexadecimal number `000C845A99` is reported as `210000537`. Tag suppliers do not always print the complete 40-bit number on the tag, so read each tag once with the device and use the ID that it reports.

**ISO 11785 tags** - These tags carry a 10-bit country (or manufacturer) code and a 38-bit national ID. The device combines both into the 15-digit number commonly used for animal tags: the three digits of the country code followed by the twelve digits of the national ID. For example, a tag with the country code `900` and the national ID `123456789` is reported as `900000123456789`.

> [!NOTE]
> The device verifies the checksum transmitted with the ID of EM4001 tags and discards readings that fail the check. The checksum of ISO 11785 tags is not verified by the device.

[!INCLUDE [](../../includes/version-footer.md)]
