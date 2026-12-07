# Match tags

By default, the RfidReader device responds to every tag it reads. The device can also store up to four tag IDs and respond only to those tags, ignoring all the others. Refer to the [connections](./ports-connections.md?tabs=rfid-module#connections) article to mount the RFID module and to present [tags](./accessories/tags.md). We will use two different tags for the rest of these examples.

This article covers how to find the ID of a tag, match it on the device, pulse the digital output when it is detected, and clear the match in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Visualize tag arrivals

To match a tag you first need its ID. Tag arrivals are reported in the [`InboundDetectionId`] event register (see [Detect tags](detect-tags.md) for more details):

:::workflow
![Visualize tag arrivals](../workflows/matchtags-visualize.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and bring each tag close to the RFID module in turn. The visualizer will display:

```text
210000537@8.412512
210000503@11.036
```

The first value of each line is the ID of the tag. Note the ID of the tag you want to match.

## Configure tag matching

The [`MatchTagId0`], [`MatchTagId1`], [`MatchTagId2`] and [`MatchTagId3`] registers each store one tag ID. As soon as one of them is set, the device responds only to tags with a stored ID. Any other tag is ignored: no event is reported, the buzzer and LEDs stay off, and the digital output is not pulsed.

:::workflow
![Configure tag matching](../workflows/matchtags-configure.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter the ID of the tag to match (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then bring each tag close to the RFID module in turn. The matched tag is reported in the visualizer as before, and the other tag no longer triggers the buzzer or appears in the visualizer.

> [!NOTE]
> To match more tags, add a [`CreateMessage`] and [`MulticastSubject`] pair for each additional register, from `MatchTagId1Payload` to `MatchTagId3Payload`. Registers that are not needed can stay at `0`.

## Pulse output on match

Each stored ID has its own pulse duration register (e.g. [`MatchTagId0PulseWidth`] for [`MatchTagId0`], in milliseconds). When the tag is detected, the digital output goes high for the set time. Setting a different duration for each stored ID lets an external device tell the tags apart.

:::workflow
![Pulse output on match](../workflows/matchtags-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, press <kbd>A</kbd> to match the tag and <kbd>S</kbd> to configure the pulse, then bring the matched tag close to the RFID module. The **OUT0** LED lights for 500 ms. See [Control digital output](control-digital-output.md) to wire the output and visualize the pulses in Bonsai.

> [!NOTE]
> Set the pulse duration to `0` to detect a matched tag without pulsing the output. While tag matching is in use, the [`AnyTagIdPulseWidth`] register has no effect.

## Clear tag matching

Tag matching stays in use for as long as any of the four registers holds an ID. To make the device respond to every tag again, set the registers back to `0`.

:::workflow
![Clear tag matching](../workflows/matchtags-clear.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. Both tags are reported in the visualizer again.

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
