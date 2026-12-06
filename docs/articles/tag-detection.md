# Detecting tags

The device reports tags through two event registers. Both carry the tag ID as a number, in the format described in [Compatible tags](tags.md#how-tag-ids-are-reported).

| Register | Sent when |
|-|-|
| [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId) | A tag enters the antenna field and its ID is read. |
| [`OutboundDetectionId`](xref:Harp.RfidReader.OutboundDetectionId) | That tag leaves the antenna field. |

Events are sent only while the device is in active mode, which is the default `OperationMode` of the `RfidReader` node.

## Record arrivals and departures

:::workflow
![Workflow that reads timestamped inbound and outbound detections](../workflows/tag-detection.bonsai)
:::

Each [`Parse`](xref:Harp.RfidReader.Parse) node selects one register. Choosing the `Timestamped` variant of a register makes the node emit the value together with the device timestamp, in seconds, of the message that carried it.

The time a tag spent at the reader is the difference between the timestamps of an outbound event and of the inbound event before it with the same ID.

## What each event tells you

The two supported reader modules behave differently, because they report a tag in different ways.

| | ID-12LA (EM4001 tags) | ID-12LA-ISO (ISO 11785 tags) |
|-|-|-|
| Inbound event | Yes | Yes |
| Inbound timestamp | The moment the module signalled a tag in range | The moment the device finished receiving the ID from the module |
| Outbound event | Yes, when the module signals that the tag is out of range | No |
| ID checked for errors | Yes | No |

The module sends the ID to the microcontroller as text over a 9600 baud serial line, which takes a few tens of milliseconds. With an EM4001 tag the device takes the timestamp of the inbound event from the tag-in-range signal of the module, so that this transfer time is not added to it. The event message itself reaches the computer only after the ID has been received and checked.

An outbound event is sent only for a tag whose inbound event was sent. A reading that fails its checksum produces neither event.

## What happens on a detection

Each time the device sends an inbound event it also:

1. Starts the [notifications](notifications.md) that are enabled: the buzzer and the two `TAG DETECTED` LEDs.
2. Pulses the [digital output](digital-output.md#pulse-the-output-on-detection), if a pulse width for detections is set.

When [tag matching](tag-matching.md) is active, all of this applies only to the selected tags. Other tags are ignored and produce no events.

## Timestamps

The board has no Harp clock input, so its timestamps follow its own clock. To relate detections to data from other Harp devices, pulse the [digital output](digital-output.md) and record that pulse on a device that shares the clock of the rest of the setup.
