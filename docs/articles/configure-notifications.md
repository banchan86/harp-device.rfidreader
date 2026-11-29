# Configure notifications

The RFID Reader can signal each tag detection with its buzzer and with the detection LEDs on the top and bottom sides of the board.

This article covers how to trigger notifications, set the buzzer tone, set the LED blink, and enable notifications in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Trigger notifications

The [`HardwareNotificationsTrigger`] register starts the selected notifications immediately, without a tag. This is a quick way to check how the notifications look and sound.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!NOTE]
> The detection LEDs only blink while the `VisualIndicators` property of the [`RfidReader (Device)`] operator is set to `On`. The buzzer is not affected by this property.

Run the workflow and press <kbd>A</kbd>. The buzzer sounds and both detection LEDs blink. At power-up, each notification lasts 500 ms.

## Set buzzer tone

The [`BuzzerFrequency`] register sets the frequency of the buzzer, from 200 to 15000 Hz, and the [`BuzzerDuration`] register sets how long the buzzer sounds, in milliseconds. At power-up, the buzzer sounds at 1000 Hz for 500 ms.

:::workflow
![Set buzzer tone](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the buzzer, in Hz (e.g. `2000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the time the buzzer sounds, in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The device rejects a [`BuzzerFrequency`] value outside the 200–15000 Hz range. A [`BuzzerDuration`] value below 2 ms keeps the buzzer silent.

Run the workflow and press <kbd>S</kbd>, then <kbd>A</kbd>. The buzzer sounds at a higher pitch and for a shorter time.

## Set LED blink

Each detection LED has a duration register that sets how long the LED blinks and a period register that sets how fast it blinks (e.g. [`TopLedDuration`] and [`TopLedPeriod`] for the **TAG DETECTED** LED). Both values are in milliseconds. At power-up, each LED blinks for 500 ms with a period of 100 ms.

:::workflow
![Set LED blink](../workflows/configurenotifications-led.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED blinks, in milliseconds (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period of the LED, in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The LED turns on and off once per period, in steps of 1 ms, so use even values for the period. The device rejects a period below 2 ms, and a duration below 2 ms keeps the LED off.

Run the workflow and press <kbd>D</kbd>, then <kbd>A</kbd>. The **TAG DETECTED** LED blinks five times in one second.

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications run when a tag is detected. At power-up, the buzzer and both detection LEDs are enabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Select the notifications to run when a tag is detected (e.g. `TopLed, BottomLed` to silence the buzzer).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> [`HardwareNotificationsState`] acts on every notification of the RFID Reader. Any notification not specified in the payload will be disabled. Make sure to list every notification that should stay enabled (e.g. `TopLed, BottomLed`). To disable all of them, select `None`.

Run the workflow and press <kbd>F</kbd>, then bring a tag close to the reader. The detection LEDs blink and the buzzer stays silent. Pressing <kbd>A</kbd> still sounds the buzzer, because [`HardwareNotificationsTrigger`] starts a notification whether it is enabled or not.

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

Run the workflow. The buzzer sounds and both detection LEDs blink 2 seconds after the workflow starts.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`RfidReader (Device)`]: xref:Harp.RfidReader.Device
[`Timer`]: xref:Bonsai.Reactive.Timer
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
