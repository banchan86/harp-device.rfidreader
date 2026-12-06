# Tag matching

By default the device reports every tag it reads. Tag matching restricts it to a list of up to four tag IDs. The comparison is done on the device, so a matching tag can pulse the digital output without help from the computer, and other tags cause no reaction at all.

## Registers

| Register | Purpose | Default |
|-|-|-|
| [`MatchTagId0`](xref:Harp.RfidReader.MatchTagId0) to [`MatchTagId3`](xref:Harp.RfidReader.MatchTagId3) | The tag IDs to react to. 0 means the entry is not used. | 0 |
| [`MatchTagId0PulseWidth`](xref:Harp.RfidReader.MatchTagId0PulseWidth) to [`MatchTagId3PulseWidth`](xref:Harp.RfidReader.MatchTagId3PulseWidth) | Width, in ms, of the digital output pulse for the tag in the entry with the same number. 0 means no pulse. | 0 |

Tag matching is active while at least one of the four ID registers is not 0.

## Behavior

| | Matching inactive | Matching active, tag in the list | Matching active, tag not in the list |
|-|-|-|-|
| [Detection events](tag-detection.md) | Sent | Sent | Not sent |
| [Notifications](notifications.md) | Started | Started | Not started |
| [Digital output](digital-output.md) pulse | `AnyTagIdPulseWidth` | Pulse width of the matching entry | None |

While matching is active, `AnyTagIdPulseWidth` is not used.

## React to one tag

:::workflow
![Workflow that reports one tag only and pulses the digital output for 500 ms when it is detected](../workflows/tag-matching.bonsai)
:::

The two [`CreateMessage`](xref:Harp.RfidReader.CreateMessage) nodes run once when the workflow starts:

- `MatchTagId0` is set to 51540009381, the ID of the tag to react to.
- `MatchTagId0PulseWidth` is set to 500, so that tag pulses the digital output for 500 ms.

After that, the `Parse` node receives an inbound event only when that tag is presented. Every other tag is ignored by the device.

To react to more tags, add a `CreateMessage` node for `MatchTagId1`, `MatchTagId2` or `MatchTagId3`, and one for the matching pulse width if the tag should pulse the output. Giving each tag a different width lets the equipment connected to the output tell the tags apart.

## Find the ID of a tag

Enter the ID exactly as the device reports it. Read the tag once with the workflow in [Getting started](getting-started.md) while matching is inactive, and copy the number shown. [Compatible tags](tags.md#how-tag-ids-are-reported) explains the number format for each tag type.

## Turn matching off

Write 0 to every `MatchTagId` register that was set. The device then reports all tags again and `AnyTagIdPulseWidth` applies again.

> [!NOTE]
> If the device seems to ignore tags, check that no match ID is left over from an earlier workflow. Writing 0 to the four `MatchTagId` registers at startup rules this out.
