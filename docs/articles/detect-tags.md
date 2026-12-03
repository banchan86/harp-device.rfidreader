# Detect tags

The RFID Reader can report the ID of a tag when it enters the detection area of the RFID module, and again when it leaves. Refer to the [connections](./ports-connections.md?tabs=rfidmodule#connections) article to mount the RFID module, which we will use together with a compatible tag for the rest of these examples.

This article covers how to visualize inbound detection events and outbound detection events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

## Visualize inbound detection events

The RFID Reader reports a tag entering the detection area as an [`InboundDetectionId`] event that carries the ID of the tag. The workflow below will show you how to filter, decode and visualize the inbound detection events:

:::workflow
![Visualize inbound detection events](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and hold a tag close to the RFID module. The buzzer sounds, the **TAG DETECTED** LEDs blink, and the visualizer will display:

```text
210000537@8.531008
```

The first number is the ID of the tag, and the second number is the timestamp on the device clock. How the ID is built depends on the tag:

- For EM4001 tags, the ID is the 40-bit number stored in the tag (e.g. a tag that stores `000C845A99` in hexadecimal is reported as `210000537`).
- For ISO 11785 tags, the ID is the country code followed by the 12-digit identification code, read as a single decimal number.

> [!TIP]
> For EM4001 tags, the timestamp marks the moment the tag entered the detection area, not the moment the device finished reading its ID.

> [!WARNING]
> With ISO 11785 tags, the device keeps reporting [`InboundDetectionId`] events for as long as the tag stays in the detection area.

## Visualize outbound detection events

The RFID Reader reports a tag leaving the detection area as an [`OutboundDetectionId`] event that carries the ID of the tag that left. The workflow below will show you how to filter, decode and visualize the outbound detection events:

:::workflow
![Visualize outbound detection events](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, hold a tag close to the RFID module, then move it away. The visualizer will display:

```text
210000537@10.215008
```

The first number is the ID of the tag that left the detection area, and the second number is the timestamp on the device clock.

> [!WARNING]
> The device reports [`OutboundDetectionId`] events for EM4001 tags only. No event is reported when an ISO 11785 tag leaves the detection area.

> [!WARNING]
> **TODO**: The ISO 11785 behavior in the two warnings of this article is tracked in [issue #14](https://github.com/harp-tech/device.rfidreader/issues/14) and may change with a firmware update. Revise both warnings when the issue is resolved.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
