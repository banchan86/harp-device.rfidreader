# Match tags

The RFID Reader can limit its detection reports to up to four selected tags, and emit a pulse of a different width on its digital output for each of them. Refer to the [connections](./ports-connections.md?tabs=digitaloutput#connections) article to connect the digital output to a digital input on an external device. We will use this setup for the rest of these examples.

This article covers how to set a tag ID to match and set the pulse width for a matched tag in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

> [!WARNING]
> **TODO**: Verify tag matching on hardware before publishing this article. A review of the firmware source (v1.1 to v1.4) indicates that, after the first matching tag is detected, the device stops reading further tags until it is reset.

## Set tag ID to match

The RFID Reader has four match slots, and each slot has a register that holds the ID of one tag to match (e.g. [`MatchTagId0`] for slot 0). While at least one slot holds an ID other than 0, only tags whose ID matches a slot are reported, trigger the notifications, and pulse the digital output. All four slots hold 0 when the device powers up, so every tag is reported.

:::workflow
![Set tag ID to match](../workflows/matchtags-tagid.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag to match (e.g. `210000537`). To stop matching this slot in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> To find the ID of a tag, read it once by following the [Detect tags](detect-tags.md) article.

Run the workflow and press <kbd>A</kbd>, then hold the matching tag over the RFID module. The buzzer sounds and the detection LEDs blink. Any other tag is ignored.

## Set pulse width for matched tag

Each match slot has a pulse width register that sets the duration, in milliseconds, of the pulse emitted on the digital output when the tag in that slot is detected (e.g. [`MatchTagId0PulseWidth`] for slot 0). The pulse is disabled when the device powers up.

:::workflow
![Set pulse width for matched tag](../workflows/matchtags-pulsewidth.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the duration of the pulse in milliseconds (e.g. `500`) to enable the pulse for this slot. To disable it in the future, set `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> Give each slot a different pulse width to let an external device tell the matched tags apart from the length of the pulse.

Run the workflow and press <kbd>S</kbd>, then hold the matching tag over the RFID module. The digital output goes high for half a second.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
