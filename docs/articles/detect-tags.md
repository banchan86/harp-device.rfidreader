# Detect tags

The RFID Reader can detect an RFID tag as it enters and leaves the range of its antenna, and report the ID of the tag with a hardware timestamp. These examples need a [compatible tag](./device.md#key-features) to present to the reader.

This article covers how to visualize inbound detection events, visualize outbound detection events, and filter tags by ID in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Detect tags](../workflows/detecttags-toplevel.bonsai)
:::

## Visualize inbound detection events

The RFID Reader reports every tag that enters the range of the antenna as an [`InboundDetectionId`] event. The workflow below will show you how to filter, decode and visualize the inbound detection events:

:::workflow
![Visualize inbound detection events](../workflows/detecttags-inbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedInboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and present a tag to the reader. The visualizer will display:

```text
210000537@10.351072
```

The first number is the ID of the tag, and the second number is the timestamp on the device clock. For 125 kHz tags, the timestamp marks the moment the tag came into range.

> [!NOTE]
> When the workflow starts, the visualizer shows a `0` before any tag is presented. This is the value recorded by the register dump of the [`Device`] operator, not a detection.

## Visualize outbound detection events

The RFID Reader reports a tag that leaves the range of the antenna as an [`OutboundDetectionId`] event, which carries the same ID as the inbound detection event. The workflow below will show you how to filter, decode and visualize the outbound detection events:

:::workflow
![Visualize outbound detection events](../workflows/detecttags-outbound.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedOutboundDetectionId`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow, present a tag to the reader, and move it away. The visualizer will display:

```text
210000537@12.874944
```

The first number is the ID of the tag, and the second number is the timestamp on the device clock.

> [!NOTE]
> Outbound detection events are reported for 125 kHz EM4001 tags only. A reader fitted with the ISO 11785 module does not report them.

## Filter tags by ID

The RFID Reader has four match registers, each holding one tag ID to look for (e.g. [`MatchTagId0`] for the first ID). While any of them holds an ID, only tags with a matching ID are reported and notified, and every other tag is ignored. A match register set to `0` is not used, which is the state of all four at power-up.

:::workflow
![Filter tags by ID](../workflows/detecttags-filter.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag to report (e.g. `210000537`). To report every tag again in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> **TODO**: Verify on hardware that tags are still detected after the first matched tag. In the firmware source (v1.1 and later), the detection routine leaves early when a tag matches and does not reset its receive buffer, so later tags may not be read until the device restarts.

Run the workflow and press <kbd>A</kbd>. The tag with the matching ID is reported as before, and other tags no longer produce events or notifications.

## Alternative: filter tags with Timer

You can replace [`KeyDown`] with other operators to filter tags with other triggers in Bonsai, for instance a [`Timer`] to send triggers after a set time has elapsed.

:::workflow
![Alternative: filter tags with Timer](../workflows/detecttags-timer.bonsai)
:::

- Insert a [`Timer`] operator and configure the following properties:
    - `DueTime` - Set the number of seconds to wait after the workflow starts to set the filter (e.g. `00:00:02` for two seconds).
    - `Period` - Leave this unspecified so that the [`Timer`] only triggers once.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag to report (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow. The filter is set 2 seconds after the workflow starts.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`Device`]: xref:Harp.RfidReader.Device
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Timer`]: xref:Bonsai.Reactive.Timer
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
