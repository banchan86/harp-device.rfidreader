# Configure notifications

The RFID Reader can signal each tag detection with its onboard buzzer and with two LEDs, the [TAG DETECTED](./ports-connections.md#indicators) LED on the top side of the board and the [D1](./ports-connections.md#indicators) LED on the bottom side. The same notifications can also be started from Bonsai.

This article covers how to trigger notifications, set the buzzer tone, set the LED blink pattern, and enable detection notifications in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Trigger notifications

The [`HardwareNotificationsTrigger`] register starts the selected notifications immediately, without a tag. It is a convenient way to check the buzzer and LED settings made in the following sections.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to start (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The LEDs stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`. The buzzer is not affected.

Run the workflow and press <kbd>A</kbd>. With the power-up settings, the buzzer sounds at 1 kHz and both LEDs blink for 500 ms.

## Set the buzzer tone

The [`BuzzerFrequency`] register sets the pitch of the buzzer, and the [`BuzzerDuration`] register sets how long it sounds.

:::workflow
![Set the buzzer tone](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the buzzer in Hz (e.g. `2000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the time the buzzer sounds in milliseconds (e.g. `1000`). A value below `2` turns the buzzer notification off.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The device only accepts frequencies from 200 to 15000 Hz. A value outside this range is rejected and the previous frequency is kept.

Run the workflow and press <kbd>S</kbd> to send the settings. Press <kbd>A</kbd> to hear the new tone for one second.

## Set the LED blink pattern

Each LED has a period register that sets how fast it blinks and a duration register that sets how long the notification lasts (e.g. [`TopLedPeriod`] and [`TopLedDuration`] for the **TAG DETECTED** LED on the top side).

:::workflow
![Set the LED blink pattern](../workflows/configurenotifications-led.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in milliseconds (e.g. `200`). The LED is turned on for half of the period and turned off for the other half.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED blinks in milliseconds (e.g. `1000`). A value below `2` turns this LED notification off.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The period is rounded down to an even number of milliseconds, and the device rejects a period below 2 ms. To keep the LED turned on for the whole notification without blinking, set a period of at least twice the duration.

Run the workflow and press <kbd>D</kbd> to send the settings. Press <kbd>A</kbd> and the **TAG DETECTED** LED blinks five times in one second.

## Enable detection notifications

The [`HardwareNotificationsState`] register selects which notifications start when a tag is detected. All three are enabled at power-up.

:::workflow
![Enable detection notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Select the notifications to enable (e.g. `TopLed, BottomLed` to silence the buzzer). To disable every notification in the future, select `None`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> [`HardwareNotificationsState`] acts on every notification of the RFID Reader. Any notification not specified in the payload will be disabled. Make sure to list every notification that should stay enabled (e.g. `Buzzer, TopLed, BottomLed`).

Run the workflow and press <kbd>F</kbd>. Present a tag to the reader: the LEDs blink and the buzzer stays silent. Pressing <kbd>A</kbd> still sounds the buzzer, because [`HardwareNotificationsTrigger`] starts the notifications it lists whether or not they are enabled for detection.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`Device`]: xref:Harp.RfidReader.Device
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
