# Match tags

The RFID Reader can limit detection to a selection of up to four tags, and set its digital output (**OUT0**) high for a time that depends on which of these tags was detected. Refer to the [connections](./ports-connections.md?tabs=rfidmodule#connections) article to mount the RFID module, which we will use together with a compatible tag for the rest of these examples. Then find the ID of the tag by following the [Detect tags](detect-tags.md) article.

This article covers how to set a match tag and pulse the output on a match in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Match tags](../workflows/matchtags-toplevel.bonsai)
:::

## Set match tag

Each of the four match slots has an ID register that holds the ID of a tag to match (e.g. [`MatchTagId0`] for the first slot). While any slot holds an ID other than 0, the device reports detection events and starts notifications only for tags whose ID is in one of the slots. Every other tag is ignored.

:::workflow
![Set match tag](../workflows/matchtags-setmatchtag.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0Payload`.
    - `MatchTagId0` - Set the ID of the tag to match (e.g. `210000537`). To stop matching this slot in the future, enter `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> With firmware v1.4, the device stops detecting tags after the first detection of a matched tag. Clearing the match slots does not restore detection: reset the device, for instance by reconnecting the **USB** cable.

> [!WARNING]
> **TODO**: The matching fault in the warning above is tracked in [issue #15](https://github.com/harp-tech/device.rfidreader/issues/15). Remove the warning and expand this article (clearing a slot, matching several tags) once a firmware update resolves it.

Run the workflow and press <kbd>A</kbd>, then hold the matching tag close to the RFID module. The buzzer sounds and the **TAG DETECTED** LEDs blink.

## Pulse output on match

Each match slot has a pulse width register that sets how long **OUT0** stays high when the tag in that slot is detected (e.g. [`MatchTagId0PulseWidth`] for the first slot). The device powers up with a width of 0 for every slot, which disables the pulse.

:::workflow
![Pulse output on match](../workflows/matchtags-pulseonmatch.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `MatchTagId0PulseWidthPayload`.
    - `MatchTagId0PulseWidth` - Set the pulse width in milliseconds (e.g. `500`). To disable the pulse in the future, enter `0`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd> and <kbd>S</kbd>, then hold the matching tag close to the RFID module. The [OUT0](ports-connections.md#indicator-lights) LED turns on for half a second. Refer to the [Control digital output](control-digital-output.md#visualize-output-events) article to visualize the pulse in Bonsai.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId0PulseWidth`]: xref:Harp.RfidReader.MatchTagId0PulseWidth
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
