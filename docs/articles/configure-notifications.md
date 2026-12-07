# Configure notifications

The RFID Reader device has three hardware notifications that give feedback when a tag is detected: a buzzer and two **TAG DETECTED** LEDs, one on each side of the board. The LED on the reader module side is represented as `TopLed` in Bonsai and the LED on the component side as `BottomLed`. No extra hardware is needed for these examples; a [tag](./peripherals/tags.md) is only needed to test the notifications on a detection.

This article covers how to configure the buzzer and the LEDs, trigger the notifications on demand, and select which notifications run on a detection in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

> [!NOTE]
> The LEDs only light up while the visual indicators of the device are enabled. Check that the `VisualIndicators` property of the [`Device`] operator is set to `On`. The buzzer is not affected by this property.

## Configure buzzer

The buzzer has its own frequency and duration registers, [`BuzzerFrequency`] and [`BuzzerDuration`]. By default, the buzzer sounds at 1000 Hz for 500 ms.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the tone in Hz (e.g. `2000`). Valid values are 200 to 15000.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the time the buzzer stays on in ms (e.g. `200`). The minimum value is 2.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd> to configure a 2 kHz tone that lasts 200 ms. The new configuration is used the next time the buzzer sounds, either when a tag is detected or when the notification is triggered as shown in [Trigger notifications](#trigger-notifications).

> [!NOTE]
> Commands that set the frequency outside the valid range will be rejected by the device. The Bonsai workflow will terminate with a runtime error that describes an "erroneous write command". Correct the value, then restart the workflow.

## Configure LEDs

Each LED blinks for a set time when it is triggered. The total time and the blink period are set in separate registers for each LED (e.g. [`TopLedDuration`] and [`TopLedPeriod`] for `TopLed`). By default, both LEDs blink for 500 ms with a period of 100 ms.

:::workflow
![Configure LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED keeps blinking in ms (e.g. `1000`). The minimum value is 2.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in ms (e.g. `200`). The minimum value is 2.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd> to configure the top LED to blink for one second, switching on and off every 100 ms. The new configuration is used the next time the LED is triggered.

> [!NOTE]
> To configure the bottom LED, select [`BottomLedDuration`] and [`BottomLedPeriod`] under the `Payload` property in the [`CreateMessage`] operators.

> [!TIP]
> Use even values for the blink period, as the LED switches state every half period. To keep an LED on without blinking, set the period to at least twice the duration.

## Trigger notifications

The [`HardwareNotificationsTrigger`] register runs the selected notifications immediately, without waiting for a tag. Use it to test the configuration, or to give feedback from the workflow (e.g. to sound the buzzer as a cue).

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Specify the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>. The buzzer sounds and both LEDs blink with their current configuration. Press <kbd>A</kbd> and <kbd>S</kbd> from the previous sections, then <kbd>D</kbd> again to notice the difference.

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications run when a tag is detected. All three are enabled by default: `Buzzer`, `TopLed` and `BottomLed`. Write a new selection to choose the notifications you want to keep; any notification not specified is disabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Enter `TopLed, BottomLed` to disable the buzzer and keep the LEDs.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow, press <kbd>F</kbd>, then hold a tag close to the reader module. The LEDs blink but the buzzer stays silent.

> [!TIP]
> To run the device silently and without lights, for instance to avoid cueing the animals, select `None` to disable all notifications. Tag detections are still [reported](detect-tags.md) as events.

> [!NOTE]
> This register only affects the notifications on a detection. A notification that is disabled here can still be run with [`HardwareNotificationsTrigger`].

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Device`]: xref:Harp.RfidReader.Device
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
[`BottomLedDuration`]: xref:Harp.RfidReader.BottomLedDuration
[`BottomLedPeriod`]: xref:Harp.RfidReader.BottomLedPeriod
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
