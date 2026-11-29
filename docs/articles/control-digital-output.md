# Control digital output

The RFID Reader can set its digital output (the **+** terminal) high or low from Bonsai, pulse it for a set time, and pulse it every time a tag is detected. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect the **+** terminal to a digital input on an external device. We will use this setup for the rest of these examples.

This article covers how to set the output state, pulse the output, pulse the output on tag detection, and visualize output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set output state

The [`DO0State`] register sets the logic level of the digital output.

:::workflow
![Set output state](../workflows/controldigitaloutput-state.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High` to set the output high. To clear it in the future, select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>. The **+** terminal goes high, and the LED next to the screw terminals turns on.

## Pulse output

The [`DO0PulseWidth`] register sets the digital output high for a duration given in milliseconds, after which the line returns to low.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the duration of the pulse, in milliseconds (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> To end a pulse before its duration has elapsed, write `Low` to the [`DO0State`] register.

Run the workflow and press <kbd>S</kbd>. The **+** terminal goes high for 500 ms.

## Pulse output on tag detection

The [`AnyTagIdPulseWidth`] register sets the duration of a pulse that starts every time a tag is detected. At power-up, the value is 0 and the output does not pulse on detection.

:::workflow
![Pulse output on tag detection](../workflows/controldigitaloutput-tagpulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the duration of the pulse, in milliseconds (e.g. `500`). To disable the pulse in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!NOTE]
> [`AnyTagIdPulseWidth`] applies while the device is not matching specific tags. Refer to the [Match tags](match-tags.md) article to pulse the output for selected tags only.

Run the workflow and press <kbd>D</kbd>, then bring a tag close to the reader. The **+** terminal goes high for 500 ms.

## Visualize output events

The RFID Reader reports the start and the end of every pulse on the digital output as a [`DO0State`] event stream. The workflow below will show you how to filter, decode and visualize the output events:

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualizeevents.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`FilterMessageType`] operator and set the `MessageType` property to `Event`.
- Insert a [`Parse`] operator and set the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>S</kbd>. The visualizer will display:

```text
High@15.207008
Low@15.707008
```

The first value is the new state of the digital output, and the second number is the timestamp on the device clock.

> [!NOTE]
> Events are reported for pulses only. Setting the output directly with the [`DO0State`] register does not produce an event.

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
