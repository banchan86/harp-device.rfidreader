# Detect tags

The RfidReader device reports the ID of a tag when it enters the antenna field of the [RFID module](./peripherals/rfid-module.md) and, with the ID-12LA module, when it leaves. Refer to the [connections](./ports-connections.md?tabs=rfid-module#connections) article to mount the RFID module and to present a [tag](./accessories/tags.md), which we will use for the rest of these examples.

This article covers how to visualize tag arrivals and departures, and how to interpret the tag IDs in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

## Visualize tag arrivals

The RfidReader device broadcasts the ID of a tag that enters the antenna field as an [`InboundDetectionId`] event message. The workflow below subscribes, parses, and displays these events in a visualizer window.

:::workflow
![Visualize tag arrivals](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and bring a tag close to the RFID module. The visualizer will display:

```text
210000537@12.001504
```

The first value is the payload, the ID of the tag, and the second value is the timestamp on the device clock.

> [!NOTE]
> With the default settings, the buzzer also sounds and the **TAG DETECTED** LEDs blink on every detection. See [Configure notifications](configure-notifications.md) to change or disable them.

## Visualize tag departures

When the tag leaves the antenna field, the device reports its ID once more in a different register, [`OutboundDetectionId`], which can be visualized in the same way as the arrivals:

:::workflow
![Visualize tag departures](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, bring a tag close to the RFID module, then move it away. The visualizer will display:

```text
210000537@13.250016
```

The payload is the ID of the tag that left. The time between the arrival and the departure of a tag is the time it spent in range of the antenna.

> [!NOTE]
> Departures are only reported with the ID-12LA module. With the ID-12LA-ISO module, the device reports the arrival of a tag but not its departure.

## Interpret tag IDs

Both registers report the tag ID as a single number. What the number represents depends on the tag standard:

- **EM4001-compatible tags (ID-12LA)** - The ID is the 40-bit number stored in the tag. Tag suppliers often print this number in hexadecimal. For instance, the tag `000C845A99` in hexadecimal is reported as `210000537`.
- **ISO 11785 tags (ID-12LA-ISO)** - The ID is the 15-digit animal ID, made up of a 3-digit country code followed by a 12-digit national ID. For instance, a tag with the country code `977` and the national ID `200010315148` is reported as `977200010315148`.

> [!NOTE]
> The timestamp of an arrival also depends on the module. With the ID-12LA, it marks the moment the module signals that a tag is in range. With the ID-12LA-ISO, it marks the moment the device has received the complete tag ID from the module.

> [!TIP]
> To make the device respond only to specific tags, see [Match tags](match-tags.md).

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
