# Digital output

The screw terminal carries one 5 V digital output, `OUT0`, which the registers call `DO0`. Use it to tell other equipment that a tag was detected, or to mark a moment in time on another acquisition system. [Hardware overview](hardware.md#digital-output) describes the terminal.

The output can be driven in three ways.

| Register | Effect |
|-|-|
| [`DO0State`](xref:Harp.RfidReader.DO0State) | Sets the output `High` or `Low` until the next change. |
| [`DO0PulseWidth`](xref:Harp.RfidReader.DO0PulseWidth) | Starts one pulse of the written width, in ms. |
| [`AnyTagIdPulseWidth`](xref:Harp.RfidReader.AnyTagIdPulseWidth) | Sets the width, in ms, of a pulse that starts on every detection. |

The pulse widths for individual tags are covered in [Tag matching](tag-matching.md).

The `OUT0` LED is lit while the output is high, unless the [visual indicators](notifications.md#visual-indicators) are off.

## Set the output high or low

Write `High` or `Low` to `DO0State` with a [`CreateMessage`](xref:Harp.RfidReader.CreateMessage) node. The output keeps that level until it is written again or a pulse ends.

Writing `Low` also cancels a pulse that is running.

## Send a pulse

Writing a width to `DO0PulseWidth` drives the output high for that many milliseconds and then low again.

:::workflow
![Workflow that pulses the digital output once per second and reads its state](../workflows/digital-output-pulse.bonsai)
:::

In this example a `Timer` requests a 100 ms pulse every second. The `Parse` node after the device reads `DO0State` with its timestamp.

The device sends a `DO0State` event when a pulse starts and another when it ends, so the workflow receives `High` and then `Low` for each pulse, each stamped with the time at which the output changed.

Pulses are timed on a 1 ms tick:

- A pulse starts on the next tick after it is requested, so up to 1 ms later.
- The longest pulse is 65534 ms.
- A request that arrives during a pulse replaces the remaining time with the new width. The output stays high and no new `High` event is sent.
- A pulse requested while the output was set high through `DO0State` ends by driving the output low.

## Pulse the output on detection

Write a width to `AnyTagIdPulseWidth` and the device pulses the output by itself each time it reports a tag. The pulse does not depend on the computer, so it still happens with the same delay if the software is busy.

:::workflow
![Workflow that makes the device pulse the digital output for 250 ms on every detection](../workflows/digital-output-on-detection.bonsai)
:::

The `CreateMessage` node sets the width to 250 ms once, when the workflow starts. From then on every detection produces a pulse, and the `Parse` node shows its `High` and `Low` events.

The default width is 0, which disables the pulse. Write 0 to turn it off again.

`AnyTagIdPulseWidth` applies only while tag matching is inactive. As soon as a tag ID is written to one of the match registers, only the matching tags pulse the output, each with its own width. See [Tag matching](tag-matching.md).

## Use the pulse as a synchronization signal

The device has no Harp clock input. To place detections on the timeline of another system, connect the output to a digital input of that system and enable the pulse on detection. Each detection then appears on both sides: as an `InboundDetectionId` event from this device, and as a rising edge recorded by the other system.
