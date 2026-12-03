# Configure notifications

The RFID Reader can sound its buzzer and blink its two **TAG DETECTED** LEDs every time a tag is detected, and the same notifications can be triggered directly from Bonsai. The last example in this article shows the notifications on a tag detection: refer to the [connections](./ports-connections.md?tabs=rfidmodule#connections) article to mount the RFID module, which we will use together with a compatible tag for that example.

This article covers how to trigger notifications, configure the buzzer, configure the LEDs, and enable notifications in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Trigger notifications

The [`HardwareNotificationsTrigger`] register starts the selected notifications immediately, without a tag being detected.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>. The buzzer sounds and both **TAG DETECTED** LEDs blink.

## Configure buzzer

The [`BuzzerFrequency`] register sets the pitch of the buzzer, and the [`BuzzerDuration`] register sets how long the buzzer sounds. The device powers up with a frequency of 1000 Hz and a duration of 500 ms.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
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

Run the workflow and press <kbd>S</kbd>, then press <kbd>A</kbd> to trigger the notifications. The buzzer sounds at a higher pitch and for a shorter time.

## Configure LEDs

Each **TAG DETECTED** LED has a blink period register that sets how fast the LED blinks, as well as a duration register that sets how long it keeps blinking (e.g. [`TopLedPeriod`] and [`TopLedDuration`] for the top LED). The device powers up with a blink period of 100 ms and a duration of 500 ms for both LEDs.

:::workflow
![Configure LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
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

Run the workflow and press <kbd>D</kbd>, then press <kbd>A</kbd> to trigger the notifications. The top LED blinks five times over one second, while the bottom LED blinks as before.

## Enable notifications

The [`HardwareNotificationsState`] register selects the notifications that start when a tag is detected. The device powers up with the buzzer and both LEDs enabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Select the notifications to enable (e.g. `TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> [`HardwareNotificationsState`] acts on every notification of the RFID Reader. Any notification not specified in the payload will be disabled. Make sure to list every notification that should stay enabled (e.g. `TopLed, BottomLed`).

> [!NOTE]
> A disabled notification can still be started with [`HardwareNotificationsTrigger`].

Run the workflow and press <kbd>F</kbd>, then hold a tag close to the RFID module. Both **TAG DETECTED** LEDs blink, but the buzzer stays silent.

## Alternative: trigger notifications with Timer

You can replace [`KeyDown`] with other operators to trigger notifications with other triggers in Bonsai, for instance a [`Timer`] to send triggers after a set time has elapsed.

:::workflow
![Alternative: trigger notifications with Timer](../workflows/configurenotifications-timer.bonsai)
:::

- Insert a [`Timer`] operator and configure the following properties:
    - `DueTime` - Set the number of seconds to wait after the workflow starts to trigger the notifications (e.g. `00:00:02` for two seconds).
    - `Period` - Leave this unspecified so that the [`Timer`] only triggers once.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow. The buzzer sounds and both **TAG DETECTED** LEDs blink 2 seconds after the workflow starts.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Timer`]: xref:Bonsai.Reactive.Timer
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
