# Configure notifications

The RFID Reader can signal every tag detection with its onboard buzzer and its two detection LEDs, and the same notifications can also be triggered directly from Bonsai.

This article covers how to enable notifications, trigger notifications, configure the buzzer, and configure the LEDs in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications accompany a tag detection: the buzzer, the top LED (marked **TAG DETECTED**), and the bottom LED. All three are enabled when the device powers up.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Select the notifications to enable (e.g. `TopLed, BottomLed` to keep both LEDs and silence the buzzer). To disable all notifications in the future, select `None`.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!WARNING]
> [`HardwareNotificationsState`] acts on every notification of the RFID Reader. Any notification not specified in the payload will be disabled. Make sure to list every notification that should stay enabled (e.g. `Buzzer, TopLed, BottomLed`).

> [!TIP]
> The LEDs light only while the visual indicators of the device are enabled, which is set by the `VisualIndicators` property of the [`Device`] operator. The buzzer is not affected by that property.

Run the workflow and press <kbd>A</kbd>, then hold a tag over the RFID module. The detection LEDs blink and the buzzer stays silent.

## Trigger notifications

The [`HardwareNotificationsTrigger`] register starts the selected notifications immediately, without a tag. It works whether or not the notifications are enabled for tag detections.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd>. The buzzer sounds and both detection LEDs blink.

## Configure buzzer

The [`BuzzerFrequency`] register sets the tone of the buzzer in Hz, and the [`BuzzerDuration`] register sets how long it sounds in milliseconds. At power-up the buzzer sounds at 1000 Hz for 500 ms.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the tone in Hz (e.g. `2000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the duration of the tone in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The device accepts a [`BuzzerFrequency`] between 200 and 15000 Hz and answers any other value with an error. A [`BuzzerDuration`] below `2` keeps the buzzer silent.

Run the workflow and press <kbd>D</kbd>, then press <kbd>S</kbd> to hear the new tone.

## Configure LEDs

Each detection LED has a duration register that sets how long its notification lasts (e.g. [`TopLedDuration`] for the top LED) as well as a blink period register that sets how fast it blinks during that time (e.g. [`TopLedPeriod`] for the top LED). Both are in milliseconds. At power-up each LED blinks for 500 ms with a period of 100 ms.

:::workflow
![Configure LEDs](../workflows/configurenotifications-led.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the duration of the notification in milliseconds (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in milliseconds (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

> [!TIP]
> The LED spends half of the blink period on and half off, so use even values. To keep the LED lit without blinking, set the blink period to at least twice the duration. The device answers a blink period below `2` with an error, and a duration below `2` keeps the LED off.

Run the workflow and press <kbd>F</kbd>, then press <kbd>S</kbd>. The top LED blinks more slowly, for one second.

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
[`Device`]: xref:Harp.RfidReader.Device
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Timer`]: xref:Bonsai.Reactive.Timer
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
