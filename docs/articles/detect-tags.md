# Detect tags

The RFID Reader device reports the ID of a tag when the tag enters the antenna field, and again when it leaves. Refer to the [connections](./ports-connections.md?tabs=tag#connections) article to present a tag to the device, which we will use for the rest of these examples.

This article covers how to visualize the inbound and outbound detection events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

> [!NOTE]
> The examples in this article report every tag that is read. To respond only to selected tags, see [Match tags](match-tags.md).

## Visualize inbound detections

The RFID Reader device broadcasts the ID of a tag that entered the antenna field as [`InboundDetectionId`] event messages. The workflow below subscribes, parses, and displays them in a visualizer window.

:::workflow
![Visualize inbound detections](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and hold a tag over the antenna module. The visualizer will display:

```text
210000537@12.001504
```

The first value is the payload, the ID of the tag, and the second value is the timestamp on the device clock.

> [!NOTE]
> The ID is reported as a 64-bit unsigned integer. Its meaning depends on the type of tag:
> - EM4001 tags: the 40-bit number stored in the tag. For example, a tag with the hexadecimal ID `000C845A99` is reported as `210000537`.
> - ISO 11785 tags: the 3-digit country code followed by the 12-digit national ID. For example, a tag with the country code `900` and the national ID `123456789012` is reported as `900123456789012`.

> [!NOTE]
> For EM4001 tags, the timestamp is taken when the antenna module signals that a tag is in range. For ISO 11785 tags, the timestamp is taken when the device has finished reading the ID.

## Visualize outbound detections

The RFID Reader device broadcasts the ID of a tag that left the antenna field as [`OutboundDetectionId`] event messages, which can be visualized in the same way as the inbound detections:

:::workflow
![Visualize outbound detections](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, hold a tag over the antenna module, then take it away. The visualizer will display:

```text
210000537@14.356512
```

The payload is the ID of the tag that left, and the timestamp marks the moment it went out of range. Subtract the timestamp of the inbound detection of the same tag to find how long the tag stayed in range.

> [!NOTE]
> Outbound detections are only reported for EM4001 tags. ISO 11785 tags produce an inbound detection event only.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
