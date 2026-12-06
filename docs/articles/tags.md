# Compatible tags

Which tags the device reads depends on the reader module plugged into the board. The firmware decodes the output of two pin-compatible modules from ID-Innovations.

| Reader module | Carrier frequency | Tags | ID content |
|-|-|-|-|
| ID-12LA | 125 kHz | EM4001 and compatible | 40-bit number |
| ID-12LA-ISO | 134.2 kHz | ISO 11785 FDX-B | 38-bit national ID and 10-bit country code |

The board is marked `125 KHz`, and the ID-12LA is the module shown in the photos of this documentation.

## Tag formats

EM4001-compatible tags are sold in many shapes. Glass capsules, buttons and cards all work with the ID-12LA module.

![A button tag, a glass capsule tag and a card tag](../images/accessory-compatible-tag-types.jpg){width=420}

ISO 11785 FDX-B tags are the ones used for animal identification, usually as glass capsules or ear tags. They need the ID-12LA-ISO module. That module does not read HDX tags.

> [!NOTE]
> A tag made for one carrier frequency is not read by the module for the other. Check the tag type before you buy tags or a spare module.

## Read range

The read range depends on the size of the tag and on how it is turned towards the module. The ID-12LA datasheet gives up to 12 cm for a card at a 5 V supply. Small tags such as glass capsules must come much closer. Test the range with your own tags in the final mount, because nearby metal shortens it.

## How tag IDs are reported

The device reports every ID as one unsigned 64-bit number in the [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId) and [`OutboundDetectionId`](xref:Harp.RfidReader.OutboundDetectionId) registers. The same number format is used to select tags in [Tag matching](tag-matching.md).

### EM4001 tags

An EM4001 tag holds five bytes, which the reader module outputs as ten hexadecimal digits. The device reports those five bytes as one number, with the first byte as the most significant.

| ID as hexadecimal digits | Reported value |
|-|-|
| `0C000621A5` | 51540009381 |

Manufacturers print tag numbers in different formats, and some print only part of the ID. The reliable way to learn the value of a tag is to read it once with the device.

The reader module sends a checksum with each ID. The device checks it and discards a reading that fails, so a reported EM4001 ID was received without error.

### ISO 11785 tags

An ISO 11785 tag holds a 10-bit country code and a 38-bit national ID. The device combines them into the 15-digit decimal number normally used for these tags:

```
reported value = country code × 1 000 000 000 000 + national ID
```

| Country code | National ID | Reported value |
|-|-|-|
| 620 | 12345678 | 620000012345678 |

The firmware does not check the CRC that the tag sends with an ISO 11785 ID.

## Datasheets

The module datasheets are in the [`Assets`](https://github.com/harp-tech/device.rfidreader/tree/main/Assets) folder of the repository.
