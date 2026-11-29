# Detect tags

The RFID Reader can report the ID of a tag when the tag comes into range of the reader, and again when the tag leaves. Keep a compatible tag within reach, which we will use for the rest of these examples.

This article covers how to visualize inbound detection events and visualize outbound detection events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

## Visualize inbound detection events

The RFID Reader reports a tag coming into range of the reader as an [`InboundDetectionId`] event stream. The workflow below will show you how to filter, decode and visualize the inbound detection events:

:::workflow
![Visualize inbound detection events](../workflows/detecttags-inbounddetection.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and set the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and bring a tag close to the reader. The visualizer will display:

```text
210000537@12.435488
```

The first number is the tag ID, and the second number is the timestamp on the device clock.

> [!NOTE]
> For EM4001 tags, the tag ID is the 40-bit number stored in the tag, and the timestamp marks the moment the tag came into range. For ISO 11785 tags, the tag ID is the country code followed by the 12-digit national identification code.

> [!TIP]
> At power-up, the buzzer sounds and the detection LEDs blink on every detection. Refer to the [Configure notifications](configure-notifications.md) article to change this.

## Visualize outbound detection events

The RFID Reader reports a tag leaving the range of the reader as an [`OutboundDetectionId`] event stream. The workflow below will show you how to filter, decode and visualize the outbound detection events:

:::workflow
![Visualize outbound detection events](../workflows/detecttags-outbounddetection.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and set the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, bring a tag close to the reader, and move it away. The visualizer will display:

```text
210000537@14.127008
```

The first number is the ID of the tag that left, and the second number is the timestamp on the device clock.

> [!WARNING]
> [`OutboundDetectionId`] events are reported for EM4001 tags only. The device does not report an outbound event for ISO 11785 tags.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
