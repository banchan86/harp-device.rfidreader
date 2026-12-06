# Matching tag IDs

By default the device reports every tag that it reads. It can instead compare each read against a short list of IDs and report only the tags on the list. Because the comparison happens on the device, a tag that is not on the list produces no event, no sound and no output pulse.

## How matching works

The list has four entries, held in the registers [`MatchTagId0`](xref:Harp.RfidReader.MatchTagId0), [`MatchTagId1`](xref:Harp.RfidReader.MatchTagId1), [`MatchTagId2`](xref:Harp.RfidReader.MatchTagId2) and [`MatchTagId3`](xref:Harp.RfidReader.MatchTagId3). An entry of `0` is unused.

| Match registers | Tags reported |
|-|-|
| All four are `0` (the default) | Every tag. |
| At least one is not `0` | Only tags whose ID equals one of the entries. |

When a tag matches an entry, the device behaves as it does for any reported tag: it sends the [detection events](tag-detection.md#detection-events) and fires the [buzzer and LEDs](notifications.md). It also pulses the digital output for the time set in the pulse width register of that entry, as described in [Digital output](digital-output.md#pulse-on-detection).

When a tag matches no entry, the device ignores it completely.

To report every tag again, write `0` to all four registers.

## Finding the ID to match

Write each ID in the same format that the device reports it. The simplest way to get the value is to read the tag first, with all four match registers at `0`, and copy the number from [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId). [Getting started](getting-started.md#read-a-tag) has a workflow for this.

## Example

The workflow below reports only two tags. Each [`CreateMessage`](xref:Harp.RfidReader.CreateMessage) operator writes one ID to the device when the workflow starts, and the events of the two tags come out of the [`Parse`](xref:Harp.RfidReader.Parse) operator.

:::workflow
![Report only two tags](../workflows/match-tag-ids.bonsai)
:::

To use the workflow with your own tags, select each `CreateMessage` node and replace the value of its `MatchTagId0` or `MatchTagId1` property. To match a third or fourth tag, add a `CreateMessage` operator with its `Payload` property set to `MatchTagId2Payload` or `MatchTagId3Payload`, and connect it to the `Merge` operator.
