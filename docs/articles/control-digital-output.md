# Control digital output

The RFID Reader device has one general-purpose digital output on the **OUT0** screw terminal, which is represented as `DO0` in Bonsai. The **OUT0** LED next to the screw terminal is on while the output is high, so no extra hardware is needed to follow these examples. Refer to the [connections](./ports-connections.md?tabs=digital-output#connections) article to connect the output to an external device.

This article covers how to set, clear, and pulse the output, pulse it automatically when a tag is detected, and visualize the output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set and clear output

Use the [`DO0State`] register to set the output line high and low.

:::workflow
![Set and clear output](../workflows/controldigitaloutput-setclear.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High` to set the output line high.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

In a separate branch:

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `Low` to set the output line low.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, then press <kbd>A</kbd> to set the **OUT0** line high and <kbd>S</kbd> to set it low. The **OUT0** LED turns on and off with the output.

## Pulse output

The RFID Reader device can generate hardware-timed pulses with a defined duration. Writing a duration to the [`DO0PulseWidth`] register sets the line high immediately and then low after the set time has elapsed. This ensures precise pulse timing by eliminating the delay associated with sending a separate command to set the line low.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. The **OUT0** line goes high for 500 ms and returns to low on its own, which translates to a brief flash on the **OUT0** LED.

> [!NOTE]
> Setting the output low with [`DO0State`] while a pulse is running ends the pulse immediately.

> [!TIP]
> Pulses timed by the device are preferred to timing pulses in software (e.g. pairing a set command with a delay and a clear command). Software timing is subject to non-real-time OS latency and jitter, which are most noticeable on short pulses.

## Pulse output on tag detection

The device can also pulse the output on its own every time a tag is detected, for instance to trigger an external device or to mark the detections on another acquisition system. Set the duration of this pulse in the [`AnyTagIdPulseWidth`] register. The pulse is disabled by default, with a duration of 0 ms.

:::workflow
![Pulse output on tag detection](../workflows/controldigitaloutput-detection.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse duration in ms (e.g. `100`). Set it to `0` to disable the pulse.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, press <kbd>F</kbd> once to configure the pulse, then hold a [tag](./peripherals/tags.md) close to the reader module. The **OUT0** line goes high for 100 ms each time a tag is detected.

> [!NOTE]
> This pulse applies to every tag, and only while the device is not configured to [match specific tags](match-tags.md). When tag matching is active, each matched tag has its own pulse duration instead.

## Visualize output events

The device broadcasts a [`DO0State`] event message when a pulse starts and when it ends. Use it to verify that the pulse was generated, and to log the timestamp of both edges on the device clock:

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualize.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>D</kbd>. The visualizer displays:

```text
High@20.154016
Low@20.654016
```

The first value is the payload, the state of the output line, and the second value is the timestamp on the device clock. The two events are 500 ms apart, which is the duration of the pulse.

> [!NOTE]
> The visualizer also displays the replies of the device to the commands from [Set and clear output](#set-and-clear-output), as they are messages from the same register.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`DO0State`]: xref:Harp.RfidReader.DO0State
[`DO0PulseWidth`]: xref:Harp.RfidReader.DO0PulseWidth
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
