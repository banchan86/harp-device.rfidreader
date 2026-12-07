# Detect tags

The RFID Reader device reports the ID of every [tag](./peripherals/tags.md) that enters the reading area of the [reader module](./peripherals/reader-module.md) and, for EM4001 tags, the ID of the tag when it leaves again. Refer to the [connections](./ports-connections.md?tabs=reader-module#connections) article to mount the reader module, which we will use together with an EM4001 tag for the rest of these examples.

This article covers how to visualize the timestamped detection of a tag entering and leaving the reading area in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

> [!NOTE]
> The device gives feedback on every detection with the buzzer and the **TAG DETECTED** LEDs. Refer to the [Configure notifications](configure-notifications.md) article to change or disable them.

## Visualize inbound detections

The RFID Reader device broadcasts an [`InboundDetectionId`] event message when a tag enters the reading area. The workflow below subscribes, parses, and displays these events in a visualizer window.

:::workflow
![Visualize inbound detections](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and hold a tag close to the reader module. The visualizer will display:

```text
210000537@12.001504
```

The first value is the payload, the ID of the tag as an integer, and the second value is the timestamp on the device clock.

> [!NOTE]
> The meaning of the ID depends on the type of tag. For EM4001 tags, it is the 40-bit number stored in the tag. For ISO 11785 tags, it is the country code followed by the 12-digit national ID (e.g. `977200010315148`). Refer to the [Tags](./peripherals/tags.md) article for more details.

> [!NOTE]
> If no event arrives for a tag that is otherwise detected by other readers, the device may be configured to only report specific tags. Refer to the [Match tags](match-tags.md) article to understand how to enable or disable this filter.

## Visualize outbound detections

When an EM4001 tag leaves the reading area, the device broadcasts its ID again in a different register, [`OutboundDetectionId`], which can be visualized in the same way as the inbound detections:

:::workflow
![Visualize outbound detections](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, hold a tag close to the reader module, then move it away. The visualizer will display:

```text
210000537@14.356992
```

The payload is the ID of the tag that left, and the timestamp marks the moment it left the reading area. The time between an inbound detection and the outbound detection with the same ID is the time the tag spent in the reading area.

> [!NOTE]
> Outbound detections are only reported for EM4001 tags read with the ID-12LA reader module. For ISO 11785 tags, the device only reports [inbound detections](#visualize-inbound-detections).

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
