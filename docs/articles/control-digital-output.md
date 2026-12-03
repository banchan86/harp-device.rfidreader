# Control digital output

The RFID Reader can set its digital output (**OUT0**) high for a set time every time a tag is detected, and the output can also be controlled directly from Bonsai. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect **OUT0** to a digital input on an external device. We will use this setup for the rest of these examples. The tag detection example also needs the RFID module and a compatible tag: refer to the [connections](./ports-connections.md?tabs=rfidmodule#connections) article to mount the RFID module.

This article covers how to set the output state, pulse the output, pulse the output on tag detection, and visualize output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set output state

The [`DO0State`] register sets the logic level of **OUT0**.

:::workflow
![Set output state](../workflows/controldigitaloutput-setstate.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High` to set **OUT0** high. To clear the line in the future, select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>. **OUT0** goes high and the [OUT0](ports-connections.md#indicator-lights) LED turns on.

## Pulse output

The [`DO0PulseWidth`] register sets **OUT0** high for a set time, then clears the line.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse width in milliseconds (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> A pulse sent while **OUT0** is already high keeps the line high and clears it once the pulse width has elapsed. Writing `Low` to [`DO0State`] ends a pulse before its time.

Run the workflow and press <kbd>S</kbd>. The **OUT0** LED turns on for half a second.

## Pulse output on tag detection

The [`AnyTagIdPulseWidth`] register sets the width of the pulse that the device generates on **OUT0** every time it detects a tag, without any command from Bonsai. The device powers up with a width of 0, which disables the pulse.

:::workflow
![Pulse output on tag detection](../workflows/controldigitaloutput-pulseontag.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse width in milliseconds (e.g. `500`). To disable the pulse in the future, enter `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!NOTE]
> [`AnyTagIdPulseWidth`] does not apply while the device is matching tags. Refer to the [Match tags](match-tags.md) article to pulse the output for selected tags only.

Run the workflow and press <kbd>D</kbd>, then hold a tag close to the RFID module. The **OUT0** LED turns on for half a second.

## Visualize output events

The RFID Reader reports the start and the end of every pulse on **OUT0** as [`DO0State`] events. The workflow below will show you how to filter, decode and visualize the output events:

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualizeevents.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`FilterMessageType`] operator and set the `MessageType` property to `Event`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>S</kbd>. The visualizer will display the following two lines, one after the other:

```text
High@12.411008
Low@12.911008
```

The first value is the state of **OUT0**, and the second number is the timestamp on the device clock.

> [!NOTE]
> The device reports events for pulses only. Setting or clearing the line with a [`DO0State`] command does not produce an event.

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
