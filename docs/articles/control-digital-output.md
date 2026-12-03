# Control digital output

The RfidReader device has one 5 V digital output on the **OUT0** connector, which can be used to trigger or signal external devices. Refer to the [connections](./ports-connections.md?tabs=digital-output#connections) article to connect the output to an external device. The **OUT0** LED next to the connector lights up while the output is high, and we will use it as an indicator for the rest of these examples.

This article covers how to set, clear, and pulse the output from Bonsai, and how to make the device pulse the output by itself when a tag is detected.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set and clear the output

Use the [`DO0State`] register to set the output line high or low.

:::workflow
![Set and clear the output](../workflows/controldigitaloutput-setclear.bonsai)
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

Run the workflow, then press <kbd>A</kbd> to set the **OUT0** line high and turn the **OUT0** LED on, and <kbd>S</kbd> to set it low and turn the LED off.

## Pulse the output

The RfidReader device can generate hardware-timed pulses with a defined duration. Writing a duration in milliseconds to the [`DO0PulseWidth`] register sets the line high immediately and then low after the set time has elapsed. This ensures precise pulse timing by eliminating the delay associated with sending a separate command to set the line low.

:::workflow
![Pulse the output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse duration in ms (e.g. `500`). Valid values are 1–65534 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. The **OUT0** line goes high for 500 ms and returns to low on its own, which translates to a brief flash on the **OUT0** LED.

> [!NOTE]
> Setting the output low with [`DO0State`] cancels a pulse that is in progress. If the output is already high when a pulse is started, it goes low when the pulse duration has elapsed.

> [!TIP]
> Pulse mode is preferred to timing pulses in software (e.g. pairing a set command with a delay and a clear command). Software timing is subject to non-real-time OS latency and jitter, which are most noticeable on short pulses.

## Visualize output events

The device broadcasts a [`DO0State`] event message at the start and at the end of every pulse, including the pulses that it generates by itself when a tag is detected. The workflow below subscribes, parses, and displays them in a visualizer window.

:::workflow
![Visualize output events](../workflows/controldigitaloutput-visualize.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>D</kbd> to pulse the output. The visualizer will display:

```text
High@25.482016
Low@25.982016
```

The first value is the payload, the state of the output line, and the second value is the timestamp on the device clock. The two events are 500 ms apart, which is the duration of the pulse.

## Pulse on tag detection

The device can pulse the output by itself every time a tag is detected, without any command from Bonsai. Set the duration of this pulse in the [`AnyTagIdPulseWidth`] register. The pulse is disabled by default, with a duration of `0`.

:::workflow
![Pulse on tag detection](../workflows/controldigitaloutput-pulseonanytag.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse duration in ms (e.g. `500`). Enter `0` to disable the pulse.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>F</kbd> once to configure the pulse, then bring a tag close to the RFID module. The **OUT0** line goes high for 500 ms when the tag is detected, and the pulse is shown in the [visualizer](#visualize-output-events).

> [!WARNING]
> [`AnyTagIdPulseWidth`] only applies while no [match IDs](match-tags.md) are set. Once a match ID is set, the output is pulsed with the duration configured for the matched tag instead, as described in the next section.

## Pulse on matched tags

Each of the four [match IDs](match-tags.md) has its own pulse duration register (e.g. [`MatchTagId0PulseWidth`] for [`MatchTagId0`]). When a tag in the match list is detected, the output is pulsed with the duration assigned to that tag. Use different durations to tell the tags apart on the external device, or leave a duration at `0` to detect a tag without pulsing the output.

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
    - `MatchTagId0PulseWidth` - Set the pulse duration in ms (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>G</kbd> once to configure the match ID and its pulse, then bring the matching tag close to the RFID module. The **OUT0** line goes high for one second. Other tags are ignored and do not pulse the output.

[!INCLUDE [](../includes/matchtagid-warning.md)]

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`DO0State`]: xref:Harp.RfidReader.DO0State
[`DO0PulseWidth`]: xref:Harp.RfidReader.DO0PulseWidth
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
