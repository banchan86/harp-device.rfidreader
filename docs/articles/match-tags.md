# Match tags

The RFID Reader can respond to up to four selected tags only, and pulse its digital output (the **+** terminal) for a different duration for each of them. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect the **+** terminal to a digital input on an external device. We will use this setup for the rest of these examples.

This article covers how to set a tag to match and pulse the output on a match in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Set tag to match

Each of the four selectable tags has a tag ID register that holds the ID to match (e.g. [`MatchTagId0`] for the first tag). While at least one of these registers is not 0, the device reports detection events and runs notifications only for tags whose ID matches one of them. All other tags are ignored. At power-up, the four registers are 0 and every tag is reported.

:::workflow
![Set tag to match](../workflows/matchtags-settag.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag to match (e.g. `210000537`). To stop matching this tag in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> To find the ID of a tag, follow the [Detect tags](detect-tags.md) article and read the ID from the visualizer.

> [!WARNING]
> **TODO**: Verify on hardware that tags are still detected after a matching tag has been read. In firmware v1.4, the code path for a matching tag returns without resetting the receive buffer of the reader module, which suggests that later detections are missed until the device is reset.

Run the workflow and press <kbd>A</kbd>, then bring the matching tag close to the reader. The device reports the detection and runs the notifications. Bring a different tag close to the reader. Nothing happens.

## Pulse output on match

Each of the four selectable tags also has a pulse width register that sets the duration of a pulse on the digital output when that tag is detected (e.g. [`MatchTagId0PulseWidth`] for the first tag). At power-up, the four registers are 0 and the output does not pulse.

:::workflow
![Pulse output on match](../workflows/matchtags-pulse.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the duration of the pulse, in milliseconds (e.g. `500`). To disable the pulse in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then <kbd>S</kbd>, and bring the matching tag close to the reader. The **+** terminal goes high for 500 ms.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
