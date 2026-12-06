# Notifications

The device has three indicators that signal a detection without any software: a buzzer and two `TAG DETECTED` LEDs, one on each side of the board. [Hardware overview](hardware.md) shows where they are. The registers call the LED next to the reader module the **top** LED and the one on the microcontroller side the **bottom** LED.

By default all three are enabled. On every detection the buzzer sounds a 1 kHz tone for 500 ms, and both LEDs blink for 500 ms with a period of 100 ms.

## Registers

| Register | Purpose | Default | Allowed values |
|-|-|-|-|
| [`HardwareNotificationsState`](xref:Harp.RfidReader.HardwareNotificationsState) | Selects the indicators that react to a detection | `Buzzer`, `TopLed` and `BottomLed` | Any combination, or `None` |
| [`BuzzerFrequency`](xref:Harp.RfidReader.BuzzerFrequency) | Tone of the buzzer, in Hz | 1000 | 200 to 15000 |
| [`BuzzerDuration`](xref:Harp.RfidReader.BuzzerDuration) | Time the buzzer sounds, in ms | 500 | 2 or more |
| [`TopLedDuration`](xref:Harp.RfidReader.TopLedDuration) | Time the top LED notification lasts, in ms | 500 | 2 or more |
| [`BottomLedDuration`](xref:Harp.RfidReader.BottomLedDuration) | Time the bottom LED notification lasts, in ms | 500 | 2 or more |
| [`TopLedPeriod`](xref:Harp.RfidReader.TopLedPeriod) | Blink period of the top LED, in ms | 100 | 2 or more |
| [`BottomLedPeriod`](xref:Harp.RfidReader.BottomLedPeriod) | Blink period of the bottom LED, in ms | 100 | 2 or more |
| [`HardwareNotificationsTrigger`](xref:Harp.RfidReader.HardwareNotificationsTrigger) | Starts the selected indicators immediately | | Any combination |

The device rejects a `BuzzerFrequency` outside its range and a blink period below 2 ms, and answers such a write with an error.

## Configure the indicators

Send one `Write` message for each register you want to change. A [`CreateMessage`](xref:Harp.RfidReader.CreateMessage) node with no input sends its message once when the workflow starts, so merging several of them configures the device at startup.

:::workflow
![Workflow that configures the buzzer and the top LED when it starts](../workflows/notifications-configure.bonsai)
:::

This example:

- Enables the buzzer and the top LED and disables the bottom LED, with `HardwareNotificationsState` set to `Buzzer, TopLed`.
- Shortens the tone to 200 ms and raises it to 2 kHz.
- Makes the top LED blink for one second with a period of 250 ms.

To change what a `CreateMessage` node writes, select the register in its `Payload` property and then edit the value that appears under it.

> [!TIP]
> Send the whole configuration at the start of every workflow. The device is then in a known state whatever was written to it before.

### Silence the device

Set `HardwareNotificationsState` to `None` to disable all three indicators, or leave out `Buzzer` to keep only the LEDs. Detections are still reported to the computer.

### Blink or steady light

An LED notification starts with the LED on and toggles it every half period until the duration ends. An odd period is rounded down to an even number of milliseconds.

For a steady light without blinking, set the period to at least twice the duration. For example, a duration of 500 ms with a period of 1000 ms gives one 500 ms flash.

## Trigger a notification from software

Writing to `HardwareNotificationsTrigger` starts the selected indicators immediately, with the durations, period and frequency currently configured. It works for an indicator even when that indicator is disabled in `HardwareNotificationsState`, so the buzzer can be used as a cue from software while staying silent on detections.

:::workflow
![Workflow that sounds the buzzer every two seconds](../workflows/notifications-trigger.bonsai)
:::

In this example a `Timer` emits a value every two seconds, and each value makes `CreateMessage` send a trigger for the buzzer.

## Visual indicators

The LEDs also obey the general Harp setting for visual indicators, which is the `VisualIndicators` property of the `RfidReader` node. While it is `Off`, neither `TAG DETECTED` LED lights up, whatever the notification registers say. The buzzer is not affected.
