# Detect tags

The RFID Reader can detect a tag when it enters the detection area above the RFID module, and again when it leaves. Each detection is reported with the unique ID of the tag and a hardware timestamp.

This article covers how to visualize inbound detection events and visualize outbound detection events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

## Visualize inbound detection events

The RFID Reader reports a tag entering the detection area as an [`InboundDetectionId`] event. The workflow below will show you how to filter, decode and visualize the inbound detection events:

:::workflow
![Visualize inbound detection events](../workflows/detecttags-visualizeinbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and hold a tag over the RFID module. The visualizer will display:

```text
210000537@10.351072
```

The first number is the ID of the tag, and the second number is the timestamp on the device clock.

> [!TIP]
> The ID is the five data bytes stored in the tag, read as one number. The number printed on a tag may show only part of these bytes, so read each tag once to learn the ID that the RFID Reader reports for it.

> [!NOTE]
> The timestamp marks the moment the RFID module signals that a tag is in range, slightly before the ID has been read from the tag.

## Visualize outbound detection events

The RFID Reader reports a tag leaving the detection area as an [`OutboundDetectionId`] event, which carries the ID of the tag that left. The workflow below will show you how to filter, decode and visualize the outbound detection events:

:::workflow
![Visualize outbound detection events](../workflows/detecttags-visualizeoutbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, hold a tag over the RFID module, then move it away. The visualizer will display:

```text
210000537@12.846016
```

The first number is the ID of the tag that left, and the second number is the timestamp on the device clock. The difference between the outbound and inbound timestamps of the same tag is the time the tag spent in the detection area.

> [!WARNING]
> [`OutboundDetectionId`] events are reported only for 125 kHz tags read with the ID-12LA module. ISO 11784/5 tags read with the ID-12LA-ISO module produce [`InboundDetectionId`] events only.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
