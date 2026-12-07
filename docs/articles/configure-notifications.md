# Configure notifications

The RfidReader device signals every tag detection with three notifications: the buzzer, the top **TAG DETECTED** LED on the module side of the board and the bottom **TAG DETECTED** LED on the terminal side. Refer to the [connections](./ports-connections.md?tabs=tag#connections) article to mount the RFID module and to present a tag, which we will use for the rest of these examples.

This article covers how to select the active notifications, configure the buzzer and the LEDs, and trigger the notifications from Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications the device produces when a tag is detected. All three are enabled by default: `Buzzer`, `TopLed` and `BottomLed`. Write a new selection to choose the notifications you want to keep; any notification not specified is disabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Enter `TopLed, BottomLed` to disable the buzzer and keep both LEDs.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then bring a tag close to the RFID module. The LEDs blink and the buzzer stays silent. Select `None` to disable all three notifications.

> [!TIP]
> The buzzer is enabled by default. Disable it for experiments in which the sound could act as an unintended cue for the animal.

> [!NOTE]
> The LED notifications also depend on the `VisualIndicators` property of the [`Device`] operator. When it is set to `Off`, the **TAG DETECTED** LEDs stay off regardless of the [`HardwareNotificationsState`] selection. The buzzer is not affected.

## Configure buzzer

The tone and the length of the buzzer notification are set with the [`BuzzerFrequency`] and [`BuzzerDuration`] registers.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency in Hz (e.g. `2000`). Valid values are 200 to 15000. The default is 1000.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the duration in ms (e.g. `200`). The minimum is 2. The default is 500.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd> to configure a 2 kHz tone that lasts 200 ms. The new settings apply from the next notification, which you can produce with a tag or as shown in [Trigger notifications](#trigger-notifications).

## Configure LEDs

Each **TAG DETECTED** LED blinks for a set time when it is notified. The top LED is configured with the [`TopLedDuration`] and [`TopLedPeriod`] registers, and the bottom LED with [`BottomLedDuration`] and [`BottomLedPeriod`].

:::workflow
![Configure LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED notification lasts in ms (e.g. `1000`). The minimum is 2. The default is 500.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in ms (e.g. `200`). The minimum is 2. The default is 100.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd>, then bring a tag close to the RFID module. The top LED blinks five times in one second: with a period of 200 ms, it is on for 100 ms and off for 100 ms. The bottom LED keeps its previous settings.

> [!NOTE]
> Use even values for the blink periods. The LED is on for half of the period and off for the other half, and an odd period is rounded down to an even value.

> [!NOTE]
> To light an LED without blinking for the whole notification, set its period to twice its duration or more.

## Trigger notifications

The [`HardwareNotificationsTrigger`] register produces the selected notifications immediately, without a tag. Use it to try out the buzzer and LED settings, or to use the buzzer and the LEDs as cues that are controlled from Bonsai.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Select the notifications to trigger (e.g. `Buzzer`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>F</kbd>. The buzzer sounds with the configured frequency and duration.

> [!NOTE]
> A triggered notification does not depend on the [`HardwareNotificationsState`] selection. The buzzer can be triggered from Bonsai even when it is disabled for tag detections.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`Device`]: xref:Harp.RfidReader.Device
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
[`BottomLedDuration`]: xref:Harp.RfidReader.BottomLedDuration
[`BottomLedPeriod`]: xref:Harp.RfidReader.BottomLedPeriod
