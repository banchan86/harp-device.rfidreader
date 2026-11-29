# Control digital output

The RFID Reader can emit a TTL pulse on its digital output every time a tag is detected, and the output can also be controlled directly from Bonsai. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect the digital output to a digital input on an external device. We will use this setup for the rest of these examples.

This article covers how to set the output state, pulse the output, pulse the output on tag detection, and visualize output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set output state

The [`DO0State`] register sets the digital output high or low. The output keeps its state until another command changes it.

:::workflow
![Set output state](../workflows/controldigitaloutput-state.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High` to set the output high. To set it low in the future, select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>. The digital output goes high and the output LED next to the screw terminal lights.

## Pulse output

The [`DO0PulseWidth`] register sets the output high for a duration in milliseconds, then returns it to low.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the duration of the pulse in milliseconds (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> To end a pulse early, set the output low with [`DO0State`]. Avoid writing `0` to [`DO0PulseWidth`] during a pulse: it stops the pulse timer and leaves the output high.

Run the workflow and press <kbd>S</kbd>. The digital output goes high for half a second.

## Pulse output on tag detection

The [`AnyTagIdPulseWidth`] register sets the duration, in milliseconds, of a pulse that the RFID Reader emits on its own every time it detects a tag. The pulse is disabled when the device powers up.

:::workflow
![Pulse output on tag detection](../workflows/controldigitaloutput-detectionpulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the duration of the pulse in milliseconds (e.g. `500`) to enable the detection pulse. To disable it in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!NOTE]
> This pulse applies while the RFID Reader reports every tag. When it is set to report selected tags only, each selected tag has its own pulse width instead. Refer to the [Match tags](match-tags.md) article to find out more.

Run the workflow and press <kbd>D</kbd>, then hold a tag over the RFID module. The digital output goes high for half a second.

## Visualize output events

The RFID Reader reports the start and the end of every timed pulse on the digital output as a [`DO0State`] event stream. The workflow below will show you how to filter, decode and visualize the output events:

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualizeevents.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`FilterMessageType`] operator and set the `MessageType` property to `Event`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>S</kbd>. The visualizer will display one line when the pulse starts and another when it ends:

```text
High@25.412992
Low@25.912992
```

The first value is the new state of the digital output, and the second number is the timestamp on the device clock.

> [!NOTE]
> Only timed pulses are reported as events. Setting the output directly with [`DO0State`] is answered with a reply to the command, which the [`FilterMessageType`] operator removes.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`DO0PulseWidth`]: xref:Harp.RfidReader.DO0PulseWidth
[`DO0State`]: xref:Harp.RfidReader.DO0State
[`FilterMessageType`]: xref:Bonsai.Harp.FilterMessageType
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
