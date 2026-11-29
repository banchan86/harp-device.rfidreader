# Control digital output

The RFID Reader device has one general-purpose 5 V digital output, **DO0**, on the screw terminal. Refer to the [connections](./ports-connections.md?tabs=digital-output#connections) article to connect the output to an external device. The **Output LED** next to the screw terminal is lit while the line is high, and we will use it as an indicator for the rest of these examples.

This article covers how to set, clear, and pulse the output on command, pulse it when a tag is detected, and visualize the output events in Bonsai.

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
    - `DO0State` - Select `High`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

In a separate branch:

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, then press <kbd>A</kbd> to set the **DO0** line high and turn the Output LED on, and <kbd>S</kbd> to set it low and turn the LED off.

## Pulse output

The RFID Reader device can generate hardware-timed pulses with a defined duration. Writing a duration in milliseconds to the [`DO0PulseWidth`] register sets the line high and then low after the set time has elapsed. This ensures precise pulse timing by eliminating the delay associated with sending a separate command to set the line low.

:::workflow
![Pulse output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. The **DO0** line goes high for 500 ms and returns to low on its own, which translates to a brief flash on the Output LED.

> [!NOTE]
> A pulse can be ended early by setting the line low with the `S` key from [Set and clear output](#set-and-clear-output).

> [!TIP]
> Pulses are preferred to timing the output in software (e.g. pairing a set command with a delay and a clear command). Software timing is subject to non-real-time OS latency and jitter, which are most noticeable on short pulses.

## Pulse on tag detection

The RFID Reader device can pulse the output by itself whenever a tag is detected, without waiting for a command from the computer. Set the duration of this pulse in the [`AnyTagIdPulseWidth`] register, in milliseconds. The default value of `0` disables the pulse.

:::workflow
![Pulse on tag detection](../workflows/controldigitaloutput-pulseontag.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>F</kbd> once to configure the pulse, then hold a tag over the antenna module. The **DO0** line goes high for 500 ms each time a tag is detected.

> [!NOTE]
> [`AnyTagIdPulseWidth`] only applies while no [match IDs](match-tags.md) are set. Once a match ID is set, the pulse duration of each matched tag is taken from its own register, as shown in the next section.

## Pulse on matched tags

Each of the four [match IDs](match-tags.md) has its own pulse duration register (e.g. [`MatchTagId0PulseWidth`] for [`MatchTagId0`], in milliseconds), so that different tags can produce pulses of different durations. Tags that are not on the list do not pulse the output.

:::workflow
![Pulse on matched tags](../workflows/controldigitaloutput-pulseonmatch.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `G`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Enter the ID of the tag to match (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the pulse duration in ms (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>G</kbd> once to configure the match ID and its pulse, then hold the matching tag over the antenna module. The **DO0** line goes high for 500 ms. Holding any other tag over the antenna module has no effect.

[!INCLUDE [](../includes/matchtagid-warning.md)]

## Visualize output events

The RFID Reader device broadcasts the changes of the **DO0** line during a pulse as [`DO0State`] event messages. The workflow below subscribes, parses, and displays them in a visualizer window.

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualizeevents.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and send a pulse with the `D` key from [Pulse output](#pulse-output). The visualizer will display:

```text
High@25.301024
Low@25.801024
```

The first value is the payload, the state of the **DO0** line, and the second value is the timestamp on the device clock. The two timestamps mark the start and the end of the 500 ms pulse.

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
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
