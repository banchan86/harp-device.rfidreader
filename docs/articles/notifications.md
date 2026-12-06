# Buzzer and LEDs

The device signals each tag it reports with three *hardware notifications*: the buzzer, the top LED and the bottom LED. The two LEDs are the ones marked `TAG DETECTED`, one on each [side of the board](hardware.md#board-overview). You can choose which notifications fire, change how they sound and look, and fire them yourself from software.

With the default settings, a detected tag sounds the buzzer at 1 kHz for half a second and blinks both LEDs for half a second.

## Choose which notifications fire

The [`HardwareNotificationsState`](xref:Harp.RfidReader.HardwareNotificationsState) register selects the notifications that fire when a tag is reported. Its value is any combination of `Buzzer`, `TopLed` and `BottomLed`, and all three are selected by default. Write `None` to turn every notification off.

If the sound of the buzzer would disturb your experiment, leave `Buzzer` out of the selection.

## Change the notifications

| Register | Sets | Unit | Default | Range |
|-|-|-|-|-|
| [`BuzzerDuration`](xref:Harp.RfidReader.BuzzerDuration) | How long the buzzer sounds. | ms | 500 | 2 or more |
| [`BuzzerFrequency`](xref:Harp.RfidReader.BuzzerFrequency) | The pitch of the buzzer. | Hz | 1000 | 200 to 15000 |
| [`TopLedDuration`](xref:Harp.RfidReader.TopLedDuration) | How long the top LED blinks. | ms | 500 | 2 or more |
| [`TopLedPeriod`](xref:Harp.RfidReader.TopLedPeriod) | The blink period of the top LED. | ms | 100 | 2 or more |
| [`BottomLedDuration`](xref:Harp.RfidReader.BottomLedDuration) | How long the bottom LED blinks. | ms | 500 | 2 or more |
| [`BottomLedPeriod`](xref:Harp.RfidReader.BottomLedPeriod) | The blink period of the bottom LED. | ms | 100 | 2 or more |

An LED spends half of each blink period on and half off, and odd periods are rounded down to the nearest even number. To make an LED stay on for its whole duration instead of blinking, set its period to at least twice its duration.

The workflow below turns the buzzer off for detections, and makes the top LED blink more slowly and for longer.

:::workflow
![Configure the notifications](../workflows/configure-notifications.bonsai)
:::

## Fire notifications from software

Writing to the [`HardwareNotificationsTrigger`](xref:Harp.RfidReader.HardwareNotificationsTrigger) register fires the notifications in the written value immediately, with their current settings. This works for any notification, including ones that are not selected in `HardwareNotificationsState`.

The workflow below sounds the buzzer and blinks the top LED every five seconds. Replace the `Timer` with any other sequence to fire the notifications whenever that sequence produces a value, for example to give feedback that depends on which tag was detected.

:::workflow
![Fire notifications every five seconds](../workflows/trigger-notifications.bonsai)
:::

## Visual indicators

The LEDs follow the visual indicators setting of the device, which is the `VisualIndicators` property of the `RfidReader` operator. While the visual indicators are off, the LED notifications do not light, whatever their settings. The buzzer is not affected.
