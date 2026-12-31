# Configure notifications

The RFID Reader can sound its buzzer and blink its two **TAG DETECTED** LEDs every time a tag is detected, and the same notifications can be triggered directly from Bonsai. The enable notifications example in this article shows the notifications on a tag detection: refer to the [connections](./ports-connections.md?tabs=rfidmodule#connections) article to mount the RFID module, which we will use together with a compatible tag for that example.

This article covers how to trigger notifications, enable notifications, configure the buzzer, and configure the LEDs in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Trigger notifications

The [`HardwareNotificationsTrigger`] register starts the selected notifications immediately, without a tag being detected. This is the same register that was used in [First steps](bonsai.md#first-steps) and can be used to test that the buzzer and LEDs are working. In this case we trigger it with a keyboard input.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>. The buzzer sounds and both **TAG DETECTED** LEDs blink.

## Enable notifications

The [`HardwareNotificationsState`] register selects the notifications that start when a tag is detected. The device powers up with the buzzer and both LEDs enabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Select the notifications to enable (e.g. `TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> [`HardwareNotificationsState`] acts on every notification of the RFID Reader. Any notification not specified in the payload will be disabled. Make sure to list every notification that should stay enabled (e.g. `TopLed, BottomLed`).

> [!NOTE]
> [`HardwareNotificationsState`] only controls the automatic notification triggered by a tag detection, a disabled notification can still be controlled with [`HardwareNotificationsTrigger`].

Run the workflow and press <kbd>S</kbd>, then hold a tag close to the RFID module. Both **TAG DETECTED** LEDs blink, but the buzzer stays silent.

## Configure buzzer

The [`BuzzerFrequency`] register sets the pitch of the buzzer, and the [`BuzzerDuration`] register sets how long the buzzer sounds. The device powers up with a frequency of 1000 Hz and a duration of 500 ms.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the buzzer in Hz (200–15000), for instance `2000`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the time the buzzer sounds in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The device rejects a [`BuzzerFrequency`] outside the range from 200 to 15000 Hz. A [`BuzzerDuration`] below `2` keeps the buzzer silent.

Run the workflow and press <kbd>D</kbd>, then press <kbd>A</kbd> to trigger the notifications. The buzzer sounds at a higher pitch and for a shorter time.

## Configure LEDs

Each **TAG DETECTED** LED has a blink period register that sets how fast the LED blinks, as well as a duration register that sets how long it keeps blinking (e.g. [`TopLedPeriod`] and [`TopLedDuration`] for the top LED). The device powers up with a blink period of 100 ms and a duration of 500 ms for both LEDs.

:::workflow
![Configure LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED keeps blinking in milliseconds (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The LED is on for the first half of each blink period and off for the second half, so use even values for [`TopLedPeriod`]. The device rejects a period below `2`. A [`TopLedDuration`] below `2` keeps the LED off.

Run the workflow and press <kbd>F</kbd>, then press <kbd>A</kbd> to trigger the notifications. The top LED blinks five times over one second, while the bottom LED blinks as before.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
