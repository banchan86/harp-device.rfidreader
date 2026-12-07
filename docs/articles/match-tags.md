# Match tags

The RFID Reader device can be configured to respond to specific [tags](./peripherals/tags.md) only. It holds up to four tag IDs to match, and each of them can pulse the digital output for a different duration. This is useful to let the device act on its own for selected animals, for instance to open a door or deliver a reward for one animal and not for the others. Refer to the [connections](./ports-connections.md?tabs=digital-output#connections) article to connect the **OUT0** output to an external device. To follow these examples, you will need at least two tags.

This article covers how to set the tag IDs to match, pulse the digital output on a match, and clear the tag matching in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Set tag IDs to match

The device holds the tag IDs to match in four registers, [`MatchTagId0`] to [`MatchTagId3`]. A value of 0 means that the register is not used, which is the default for all four. As soon as one of them holds a tag ID, the device only reports and notifies detections of the tags with a matching ID.

:::workflow
![Set tag IDs to match](../workflows/matchtags-configure.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter the ID of the tag to match (e.g. `210000537`). Use the ID of one of your tags, as displayed in [Visualize inbound detections](#visualize-inbound-detections).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then hold each of your tags close to the reader module in turn. The device only responds to the tag with the matching ID.

> [!WARNING]
> While tag matching is active, the device ignores every other tag. No [detection event](detect-tags.md) is sent, no [notification](configure-notifications.md) runs and the digital output is not pulsed for tags that do not match.

> [!NOTE]
> To match more than one tag, set the other IDs in [`MatchTagId1`], [`MatchTagId2`] and [`MatchTagId3`] by selecting them under the `Payload` property in additional [`CreateMessage`] operators.

## Pulse output on match

Each tag ID to match has its own pulse duration register (e.g. [`MatchTagId0PulseWidth`] for [`MatchTagId0`]). When the matching tag is detected, the device sets the digital output high for this duration. The pulse is disabled by default, with a duration of 0 ms.

:::workflow
![Pulse output on match](../workflows/matchtags-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, press <kbd>A</kbd> and <kbd>S</kbd> once to configure the match, then hold the matching tag close to the reader module. The **OUT0** line goes high for 500 ms, which translates to a brief flash on the **OUT0** LED. The other tags do not pulse the output.

> [!NOTE]
> While tag matching is active, the pulse duration for any tag set in [`AnyTagIdPulseWidth`](control-digital-output.md#pulse-output-on-tag-detection) is not used.

## Clear tag matching

To report every tag again, set the registers that hold a tag ID back to 0.

:::workflow
![Clear tag matching](../workflows/matchtags-clear.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter `0` to clear the tag ID.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>, then hold each of your tags close to the reader module. The device responds to all of them again.

## Visualize inbound detections

The detections of the matching tags are reported as [`InboundDetectionId`] event messages, in the same way as when tag matching is not active (see [Detect tags](detect-tags.md) for more details):

:::workflow
![Visualize inbound detections](../workflows/matchtags-visualize.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow before pressing any key and hold each of your tags close to the reader module to display their IDs:

```text
210000537@12.001504
51540009381@15.740992
```

After pressing <kbd>A</kbd>, only the detections of the matching tag are displayed.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId1`]: xref:Harp.RfidReader.MatchTagId1
[`MatchTagId2`]: xref:Harp.RfidReader.MatchTagId2
[`MatchTagId3`]: xref:Harp.RfidReader.MatchTagId3
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
