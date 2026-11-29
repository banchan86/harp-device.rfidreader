# Match tags

By default, the RFID Reader device reports every tag that it reads. The device can also store up to four tag IDs and respond only to the tags on that list, which is useful when a reader should react to one animal and ignore its cage mates. Refer to the [connections](./ports-connections.md?tabs=tag#connections) article to present a tag to the device, and to the [Detect tags](detect-tags.md) article to read the ID of the tag you want to match.

This article covers how to set and clear the match IDs in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Set match IDs

The [`MatchTagId0`], [`MatchTagId1`], [`MatchTagId2`] and [`MatchTagId3`] registers each store one tag ID. Once any of them holds an ID, a tag is only reported when its ID is equal to one of the stored IDs.

:::workflow
![Set match IDs](../workflows/matchtags-setid.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter the ID of the tag to match (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd> to store the ID. Hold the matching tag over the antenna module: the device plays a tone, and an [inbound detection](detect-tags.md#visualize-inbound-detections) event is sent. Hold a different tag over the antenna module: the device stays silent and no event is sent.

[!INCLUDE [](../includes/matchtagid-warning.md)]

> [!NOTE]
> To match more than one tag, add a [`CreateMessage`] and [`MulticastSubject`] pair for each additional ID, selecting `MatchTagId1Payload`, `MatchTagId2Payload` or `MatchTagId3Payload` under the `Payload` property. Each match register has its own digital output pulse duration, see [Pulse on matched tags](control-digital-output.md#pulse-on-matched-tags).

## Clear match IDs

Writing `0` to a match register removes its ID from the list.

:::workflow
![Clear match IDs](../workflows/matchtags-clearid.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd>. With no IDs left on the list, the device reports every tag again.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId1`]: xref:Harp.RfidReader.MatchTagId1
[`MatchTagId2`]: xref:Harp.RfidReader.MatchTagId2
[`MatchTagId3`]: xref:Harp.RfidReader.MatchTagId3
