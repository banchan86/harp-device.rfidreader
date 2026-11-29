# Configure notifications

When a tag is detected, the RFID Reader device plays a tone on the buzzer and blinks the two notification LEDs: the **TAG DETECTED** LED on the top side of the board and the **Bottom LED** on the bottom side. No connections are required for these examples, other than a [tag](./ports-connections.md?tabs=tag#connections) to present to the device.

This article covers how to select the active notifications, configure the buzzer and the LEDs, and trigger the notifications on command in Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications are played when a tag is detected. All three are enabled by default: `Buzzer`, `TopLed` and `BottomLed`. Write a new selection to choose the notifications you want to keep; any notification not specified is disabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Enter `TopLed, BottomLed` to disable the buzzer and keep the LEDs.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then hold a tag over the antenna module. The LEDs blink but the buzzer stays silent.

> [!NOTE]
> The notification LEDs and the Output LED only light when the `VisualIndicators` property of the [`Device`] operator is set to `On`.

## Configure buzzer

The tone of the buzzer is set by the [`BuzzerFrequency`] register in Hz, and the time it stays on by the [`BuzzerDuration`] register in milliseconds. By default, the buzzer plays a 1000 Hz tone for 500 ms.

:::workflow
![Configure buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the tone in Hz (e.g. `2000`). Valid values are 200–15000 Hz.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the duration of the tone in ms (e.g. `200`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>S</kbd> to configure the buzzer. The next notification plays a shorter tone at a higher pitch.

> [!NOTE]
> Commands that set the frequency outside the valid range will be rejected by the device. The Bonsai workflow will terminate with a runtime error that describes an "erroneous write command". Correct the frequency, then restart the workflow.

## Configure LEDs

Each notification LED has a register for the time it stays active and a register for its blink period, both in milliseconds: [`TopLedDuration`] and [`TopLedPeriod`] for the **TAG DETECTED** LED, and [`BottomLedDuration`] and [`BottomLedPeriod`] for the **Bottom LED**. By default, both LEDs blink with a period of 100 ms for 500 ms.

:::workflow
![Configure LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the time the LED stays active in ms (e.g. `1000`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in ms (e.g. `200`). The minimum value is 2 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd> to configure the LED. On the next notification, the **TAG DETECTED** LED blinks five times in one second, while the **Bottom LED** keeps its default settings.

> [!NOTE]
> Use even values for the durations and periods. The LED is on for the first half of each blink period and off for the second half.

## Trigger notifications

The [`HardwareNotificationsTrigger`] register plays the selected notifications immediately, without a tag. Use it to give audible or visual feedback from Bonsai, or to check the buzzer and LED settings.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Enter the notifications to play (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>F</kbd>. The buzzer plays its tone and both LEDs blink, with the settings from the previous sections.

> [!NOTE]
> Triggered notifications are played even if they are disabled in [`HardwareNotificationsState`], which only applies to tag detections.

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
