# Detect tags

The RfidReader device reads the ID of a tag when it enters the detection area of the RFID module, and reports when the tag leaves again. Refer to the [connections](./ports-connections.md?tabs=rfid-module#connections) article to mount the [RFID module](./peripherals/rfid-module.md), and keep a compatible [tag](./peripherals/rfid-tags.md) at hand, which we will use for the rest of these examples.

This article covers how to visualize the events for tags entering and leaving the detection area in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

> [!NOTE]
> By default, the buzzer sounds and both **TAG DETECTED** LEDs blink for half a second every time a tag is detected. See [Configure notifications](configure-notifications.md) to change or disable them.

## Visualize inbound detections

The RfidReader device broadcasts an [`InboundDetectionId`] event message when it reads a tag that has entered the detection area. The workflow below subscribes, parses, and displays these events in a visualizer window.

:::workflow
![Visualize inbound detections](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and bring the tag close to the RFID module. The visualizer will display:

```text
210000537@12.001504
```

The first value is the payload, the ID of the tag, and the second value is the timestamp on the device clock. With the ID-12LA module, the timestamp marks the moment the tag came into range, rather than the moment the device finished reading its ID. See [Tag IDs](./peripherals/rfid-tags.md#tag-ids) for how the ID relates to the number printed on the tag.

> [!NOTE]
> A tag is reported once when it enters the detection area, and is not reported again while it stays there. Move the tag out of range and back in to generate a new event.

## Visualize outbound detections

When a tag that was reported leaves the detection area, the device broadcasts an [`OutboundDetectionId`] event message with the ID of that tag. These events can be visualized in the same way as the inbound detections:

:::workflow
![Visualize outbound detections](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, bring the tag close to the RFID module, then move it away. The visualizer will display:

```text
210000537@14.356288
```

The payload is the ID of the tag that left, and the timestamp marks the moment it went out of range. Subtract the timestamp of the matching [`InboundDetectionId`] event to obtain the time the tag spent in the detection area.

> [!WARNING]
> Outbound detections are only reported with the ID-12LA module. With the ID-12LA-ISO module, the device reports the inbound detection of each tag, timestamped when its ID is read, and no outbound detection.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
