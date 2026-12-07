# Control digital output

The RfidReader device has one 5 V digital output, **OUT0**, on the screw terminal. The **OUT0** LED next to the terminal is lit while the output is high, so these examples can be followed without connecting anything. Refer to the [connections](./ports-connections.md?tabs=digital-output#connections) article to wire the output to an external device.

This article covers how to set, clear, and pulse the output, how to pulse it automatically when a tag is detected, and how to visualize the output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

> [!NOTE]
> The **OUT0** output is represented as `DO0` in Bonsai.

## Set and clear output

Use the [`DO0State`] register to set the output line high or low.

:::workflow
![Set and clear output](../workflows/controldigitaloutput-setclear.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

In a separate branch:

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, then press <kbd>A</kbd> to set the **OUT0** line high and turn the **OUT0** LED on, and <kbd>S</kbd> to set it low and turn the LED off.

## Pulse output

The RfidReader device can generate hardware-timed pulses with a defined duration. Writing a duration in milliseconds to the [`DO0PulseWidth`] register sets the line high immediately, and the device sets it low again after the set time has elapsed. This ensures precise pulse timing by eliminating the delay associated with sending a separate command to set the line low.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse duration in ms (e.g. `500`). Valid values are 1–65534 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. The **OUT0** line goes high for 500 ms and returns to low on its own, which translates to a brief flash on the **OUT0** LED.

> [!TIP]
> Hardware-timed pulses are preferred to timing pulses in software (e.g. pairing a set command with a delay and a clear command). Software timing is subject to non-real-time OS latency and jitter, which are most noticeable on short pulses.

## Pulse output on tag detection

The device can also start the pulse by itself whenever a tag is detected, without a command from Bonsai. Set the duration of this pulse in the [`AnyTagIdPulseWidth`] register, in milliseconds. Use it to trigger external equipment as soon as a tag is detected, or to [mark detections](./ports-connections.md?tabs=synchronization#connections) on another Harp device. Refer to the [connections](./ports-connections.md?tabs=tag#connections) article to present a tag.

:::workflow
![Pulse output on tag detection](../workflows/controldigitaloutput-tagpulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, press <kbd>F</kbd> once to configure the pulse, then bring a tag close to the RFID module. The **OUT0** line goes high for 500 ms every time a tag is detected. Set the duration back to `0`, the default, to stop pulsing the output on detection.

> [!NOTE]
> [`AnyTagIdPulseWidth`] applies while the device responds to every tag. When [tag matching](match-tags.md) is in use, each stored tag ID has its own pulse duration instead; see [Pulse output on match](match-tags.md#pulse-output-on-match).

## Visualize output events

The device reports the state of the output in a [`DO0State`] event message at the start and at the end of every pulse. These events record exactly when the line changed on the device clock.

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualize.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>D</kbd> to pulse the output. The visualizer will display:

```text
High@25.120992
Low@25.620992
```

The first value is the payload, the state of the output, and the second value is the timestamp on the device clock. The two lines are 500 ms apart, the duration of the pulse.

## Alternative: configure with Timer

You can replace [`KeyDown`] with other operators to configure the device with other triggers in Bonsai, for instance a [`Timer`] to send the command a set time after the workflow starts.

:::workflow
![Alternative: configure with Timer](../workflows/controldigitaloutput-timer.bonsai)
:::

- Insert a [`Timer`] operator and configure the following properties:
    - `DueTime` - Set the number of seconds to wait after the workflow starts to send the command (e.g. `00:00:02` for two seconds).
    - `Period` - Leave this unspecified so that the [`Timer`] only triggers once.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow. Two seconds after the workflow starts, the pulse is configured, and from then on the **OUT0** line goes high for 500 ms every time a tag is detected.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`Timer`]: xref:Bonsai.Reactive.Timer
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`DO0State`]: xref:Harp.RfidReader.DO0State
[`DO0PulseWidth`]: xref:Harp.RfidReader.DO0PulseWidth
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
