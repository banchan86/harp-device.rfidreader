# Control digital output

The RFID Reader can set its digital output (the **+** terminal) high or low from Bonsai, and pulse it for a set time when a tag is detected. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect the **+** terminal to a digital input on an external device. We will use this setup for the rest of these examples. The [D4](./ports-connections.md#indicators) LED is turned on while the output is high, so the examples can also be followed by watching the board.

This article covers how to set the output state, pulse the output, pulse the output on detection, pulse the output on a matched tag, and visualize digital output events in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Control digital output](../workflows/controldigitaloutput-toplevel.bonsai)
:::

## Set the output state

The [`DO0State`] register sets the output high or low. The line keeps its state until the next command.

:::workflow
![Set the output state](../workflows/controldigitaloutput-state.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0StatePayload`.
    - `DO0State` - Select `High` to set the output high. To clear the line in the future, select `Low`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> Selecting `Low` also ends a pulse that is in progress.

Run the workflow and press <kbd>A</kbd>. The **+** terminal is set high and the **D4** LED is turned on.

## Pulse the output

The [`DO0PulseWidth`] register sets the output high for the given time and then clears it.

:::workflow
![Pulse the output](../workflows/controldigitaloutput-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `DO0PulseWidthPayload`.
    - `DO0PulseWidth` - Set the pulse width in milliseconds (e.g. `500`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> If the output is already high when the pulse starts, the line stays high for the pulse width and is then cleared.

Run the workflow and press <kbd>S</kbd>. The **+** terminal is cleared 500 ms later, whether the pulse set it high or it was already high from the previous section.

## Pulse the output on detection

The [`AnyTagIdPulseWidth`] register sets the width of a pulse that the device generates on its own every time a tag is detected. It is `0` at power-up, which means no pulse.

:::workflow
![Pulse the output on detection](../workflows/controldigitaloutput-detectionpulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `AnyTagIdPulseWidthPayload`.
    - `AnyTagIdPulseWidth` - Set the pulse width in milliseconds (e.g. `500`). To stop pulsing on detection in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!NOTE]
> This pulse width applies while no tag ID is set for matching. Once a match ID is set, the pulse width of the matched tag is used instead (covered in the next section).

Run the workflow and press <kbd>D</kbd>. Present a tag to the reader and the **+** terminal is set high for 500 ms.

## Pulse the output on a matched tag

Each match register has a pulse width register that sets the pulse generated when its tag is detected (e.g. [`MatchTagId0PulseWidth`] for the tag ID held in [`MatchTagId0`]). Tags without a match are ignored, as described in the [Detect tags](./detect-tags.md#filter-tags-by-id) article.

:::workflow
![Pulse the output on a matched tag](../workflows/controldigitaloutput-matchpulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag that generates the pulse (e.g. `210000537`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the pulse width in milliseconds (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> **TODO**: Verify on hardware that the output keeps pulsing on later detections of the matched tag. In the firmware source (v1.1 and later), the detection routine leaves early when a tag matches and does not reset its receive buffer, so later tags may not be read until the device restarts.

Run the workflow and press <kbd>F</kbd>. Present the tag with the matching ID and the **+** terminal is set high for one second. Other tags do not generate a pulse.

## Visualize digital output events

The RFID Reader reports the start and the end of every output pulse as [`DO0State`] events. The workflow below will show you how to filter, decode and visualize the digital output events:

:::workflow
![Visualize digital output events](../workflows/controldigitaloutput-visualizeevents.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`FilterMessageType`] operator and set the `MessageType` property to `Event`.
- Insert a [`Parse`] operator and configure the `Register` property to `TimestampedDO0State`.
- Insert a [`VisualizerWindow`] operator.

Run the workflow and press <kbd>S</kbd>. The visualizer will display:

```text
High@25.117984
Low@25.617984
```

The first value is the state of the output, and the second number is the timestamp on the device clock.

> [!NOTE]
> Only pulses are reported as events. A [`DO0State`] command sent from Bonsai, such as the one on the <kbd>A</kbd> key, does not appear in the visualizer.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`DO0PulseWidth`]: xref:Harp.RfidReader.DO0PulseWidth
[`DO0State`]: xref:Harp.RfidReader.DO0State
[`FilterMessageType`]: xref:Bonsai.Harp.FilterMessageType
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Parse`]: xref:Harp.RfidReader.Parse
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
[`VisualizerWindow`]: xref:Bonsai.Design.VisualizerWindow
