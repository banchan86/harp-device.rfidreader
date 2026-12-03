# Match tags

The RfidReader device can be restricted to a list of up to four tags, so that only those tags generate detection events, notifications and output pulses. The matching is done on the device, which makes it possible to respond to a specific animal or object without any filtering logic in Bonsai. Refer to the [Detect tags](detect-tags.md) article to read the ID of the tag you want to match, which we will use for the rest of these examples.

This article covers how to set and clear the match IDs in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Visualize inbound detections

This workflow uses the [`InboundDetectionId`] events to show which tags are detected by the device (see [Detect tags](detect-tags.md#visualize-inbound-detections) for more details):

:::workflow
![Visualize inbound detections](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and bring two different tags close to the RFID module, one after the other. The visualizer displays the ID of each tag, because the device detects every tag by default. Note down the ID of the tag you want to match.

## Set match IDs

The device has four match ID registers, [`MatchTagId0`] to [`MatchTagId3`], each holding the ID of one tag. Once any of them is set, only the tags in the match list are detected.

:::workflow
![Set match IDs](../workflows/matchtags-set.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter the ID of the tag to match (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then bring both tags close to the RFID module again. Only the tag with the matching ID sounds the buzzer and shows up in the visualizer. The other tag is ignored.

[!INCLUDE [](../includes/matchtagid-warning.md)]

> [!NOTE]
> To match more than one tag, add a [`CreateMessage`] and [`MulticastSubject`] pair for each additional tag, selecting `MatchTagId1Payload`, `MatchTagId2Payload` or `MatchTagId3Payload` under the `Payload` property. Each match ID also has its own output pulse duration, as described in [Pulse on matched tags](control-digital-output.md#pulse-on-matched-tags).

## Clear match IDs

A match ID is removed from the list by writing `0` to its register. The device goes back to detecting every tag once all four match ID registers are `0`.

:::workflow
![Clear match IDs](../workflows/matchtags-clear.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter `0` to clear the match ID.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd>, then bring both tags close to the RFID module. Both tags show up in the visualizer again.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId3`]: xref:Harp.RfidReader.MatchTagId3
