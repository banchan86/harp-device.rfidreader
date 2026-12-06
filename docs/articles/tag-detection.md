# Detecting tags

The RFID module reads a tag as soon as the tag comes within range of its antenna, and the device reports the read to the computer as a Harp event. This page describes those events, the format of the IDs they carry, and how they are timestamped.

## Detection events

| Register | Sent when | Payload |
|-|-|-|
| [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId) | A tag enters the range of the antenna and is read. | The ID of the tag. |
| [`OutboundDetectionId`](xref:Harp.RfidReader.OutboundDetectionId) | A tag that was reported leaves the range of the antenna. | The ID of the tag that left. |

Both payloads are unsigned 64-bit integers. An ID of `0` means that there is no tag.

Each inbound event also fires the [buzzer and LEDs](notifications.md), and can pulse the [digital output](digital-output.md).

> [!IMPORTANT]
> `OutboundDetectionId` events are sent only for tags read with the ID-12LA module. With the ID-12LA-ISO module, the device reports when a tag arrives but not when it leaves.

## Tag ID format

The value of the ID depends on the module that read the tag.

### ID-12LA module

An EM4001 tag stores 40 bits of data: an 8-bit version or customer number followed by a 32-bit serial number. The device reports all 40 bits as one integer, with the version number in the most significant byte.

For example, a tag holding the hexadecimal data `0C 00 06 21 A5` is reported as `51540009381`, which is `0x0C000621A5`. Convert the reported value to hexadecimal to compare it with the output of other readers. The number printed on a tag often covers only part of the 40 bits, so it may not match the reported value.

The device checks the checksum that the module sends with every read, and discards any read that fails the check.

### ID-12LA-ISO module

An ISO 11785 tag stores a 10-bit country code and a 38-bit national identification code. The device combines them into the 15-digit decimal number that is commonly used to identify animals: the three digits of the country code, followed by the twelve digits of the national identification code.

For example, a tag with country code `900` and national code `123456789012` is reported as `900123456789012`.

The device does not verify the checksum of ISO 11785 reads.

## Timestamps

Every event carries the time at which it happened, measured by the clock of the device. The moment that the timestamp marks depends on the module.

| Event | ID-12LA | ID-12LA-ISO |
|-|-|-|
| `InboundDetectionId` | The moment the module signalled that a tag came into range, before it transferred the ID. | The moment the device finished receiving the ID, a few tens of milliseconds after the module read the tag. |
| `OutboundDetectionId` | The moment the module signalled that the tag went out of range. | Not sent. |

## Example

The workflow below outputs the inbound and outbound events of the device, each with its timestamp.

:::workflow
![Timestamped inbound and outbound detection events](../workflows/tag-detection-events.bonsai)
:::

The `FilterMessageType` operator, with its `MessageType` property set to `Event`, removes the values that the device reports when the workflow starts, so only real detections pass. Each [`Parse`](xref:Harp.RfidReader.Parse) operator then outputs a value with two members: `Seconds`, the timestamp of the event in seconds, and `Value`, the ID of the tag.

With the ID-12LA module, the difference between the timestamps of the outbound and inbound events of a tag is the time that the tag stayed in range.
