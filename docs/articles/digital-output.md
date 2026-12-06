# Digital output

The device has one digital output, on the [screw terminal](hardware.md#digital-output) of the board. Use it to tell other equipment that a tag was detected, for example to trigger a camera or to mark the detection in a recording system. The `OUT0` LED is lit while the output is high.

There are three ways to drive the output:

| Method | Register | Use it to |
|-|-|-|
| [Pulse on detection](#pulse-on-detection) | [`AnyTagIdPulseWidth`](xref:Harp.RfidReader.AnyTagIdPulseWidth) or `MatchTagId0PulseWidth` to `MatchTagId3PulseWidth` | Signal every detection without any delay from the computer. |
| [Pulse on command](#pulse-on-command) | [`DO0PulseWidth`](xref:Harp.RfidReader.DO0PulseWidth) | Send a pulse of a set width from software. |
| [Set the state](#set-the-state) | [`DO0State`](xref:Harp.RfidReader.DO0State) | Hold the output high or low from software. |

All pulse widths are in milliseconds, up to 65534 ms.

## Pulse on detection

The device can pulse the output by itself each time it reports a tag. Because the computer is not involved, the pulse follows the detection with no software delay.

Which register sets the width of the pulse depends on whether the device is [matching tag IDs](tag-matching.md):

| Matching | Tag detected | Pulse width register |
|-|-|-|
| Off | Any tag | [`AnyTagIdPulseWidth`](xref:Harp.RfidReader.AnyTagIdPulseWidth) |
| On | The tag in `MatchTagId0` | [`MatchTagId0PulseWidth`](xref:Harp.RfidReader.MatchTagId0PulseWidth) |
| On | The tag in `MatchTagId1` | [`MatchTagId1PulseWidth`](xref:Harp.RfidReader.MatchTagId1PulseWidth) |
| On | The tag in `MatchTagId2` | [`MatchTagId2PulseWidth`](xref:Harp.RfidReader.MatchTagId2PulseWidth) |
| On | The tag in `MatchTagId3` | [`MatchTagId3PulseWidth`](xref:Harp.RfidReader.MatchTagId3PulseWidth) |

All of these registers are `0` by default, which means that no pulse is sent. Giving each matched tag a different pulse width lets the equipment that receives the pulse tell the tags apart.

The workflow below makes the device send a 500 ms pulse for every tag.

:::workflow
![Pulse the digital output for every tag](../workflows/pulse-on-any-tag.bonsai)
:::

The workflow below sends a 1 s pulse for one specific tag, and ignores all other tags.

:::workflow
![Pulse the digital output for one tag](../workflows/pulse-on-matched-tag.bonsai)
:::

## Pulse on command

Writing a width to [`DO0PulseWidth`](xref:Harp.RfidReader.DO0PulseWidth) starts a pulse of that width within a millisecond.

The workflow below sends a 100 ms pulse every two seconds. Replace the `Timer` with any other sequence to send a pulse whenever that sequence produces a value.

:::workflow
![Send a pulse every two seconds](../workflows/trigger-pulse.bonsai)
:::

## Set the state

Writing `High` or `Low` to [`DO0State`](xref:Harp.RfidReader.DO0State) sets the output and leaves it there. To do this from a workflow, use a [`CreateMessage`](xref:Harp.RfidReader.CreateMessage) operator with its `Payload` property set to `DO0StatePayload`.

Writing `Low` also ends any pulse that is in progress.

## Output events

Whenever a pulse starts or ends, the device sends a [`DO0State`](xref:Harp.RfidReader.DO0State) event: `High` when the pulse starts and `Low` when it ends. The events are timestamped by the device, so they record exactly when the output changed. Both workflows in [Pulse on detection](#pulse-on-detection) output these events from their [`Parse`](xref:Harp.RfidReader.Parse) operator.

The device sends these events for pulses only. Setting the state by writing to `DO0State` does not produce an event.
