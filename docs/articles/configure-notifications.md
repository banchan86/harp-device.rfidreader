# Configure notifications

The RfidReader device signals every tag detection with three onboard notifications: the buzzer, and the two **TAG DETECTED** LEDs. The LED on the side of the RFID module is represented as `TopLed` in Bonsai, and the LED on the side of the buzzer as `BottomLed`. Refer to the [ports](./ports-connections.md#ports) article to locate them on the device. No additional hardware is required for these examples, but keep a [tag](./peripherals/rfid-tags.md) at hand to test the notifications.

This article covers how to enable and disable the notifications, configure the buzzer and the LEDs, and trigger the notifications from Bonsai.

The complete workflow is shown below. Copy and paste it into Bonsai to get started immediately, or build each section by following the step-by-step instructions in the following sections.

:::workflow
![Configure notifications](../workflows/configurenotifications-toplevel.bonsai)
:::

> [!NOTE]
> The **TAG DETECTED** LEDs only light up while the `VisualIndicators` property of the [`Device`] operator is set to `On`. The buzzer is not affected by this property.

## Enable notifications

The [`HardwareNotificationsState`] register selects which notifications are used when a tag is detected. All three are enabled by default: `Buzzer`, `TopLed` and `BottomLed`. Write a new selection to choose the notifications you want to keep; any notification not specified is disabled.

:::workflow
![Enable notifications](../workflows/configurenotifications-enable.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `A`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Enter `TopLed, BottomLed` to disable the buzzer and keep both LEDs.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

In a separate branch:

- Insert a [`KeyDown`] operator and set the `Filter` property to `S`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsStatePayload`.
    - `HardwareNotificationsState` - Enter `Buzzer, TopLed, BottomLed` to enable all the notifications.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>A</kbd>, then bring a tag close to the RFID module. The LEDs blink but the buzzer stays silent. Press <kbd>S</kbd> and present the tag again to hear the buzzer.

> [!TIP]
> Select `None` to disable all the notifications, for instance when the sound or the light could act as an unintended cue for the animal. Tag detections are still reported as [events](detect-tags.md).

## Configure the buzzer

The tone of the buzzer is set with the [`BuzzerFrequency`] register, and the time it sounds for with the [`BuzzerDuration`] register. By default, the buzzer plays a 1000 Hz tone for 500 ms.

:::workflow
![Configure the buzzer](../workflows/configurenotifications-buzzer.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `D`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerFrequencyPayload`.
    - `BuzzerFrequency` - Set the frequency of the tone in Hz (e.g. `2000`). Valid values are 200–15000 Hz.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `BuzzerDurationPayload`.
    - `BuzzerDuration` - Set the duration of the tone in ms (e.g. `200`). Valid values start at 2 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>D</kbd> to configure the buzzer, then bring a tag close to the RFID module. The buzzer plays a shorter, higher tone.

> [!NOTE]
> Commands that set the frequency outside the valid range will be rejected by the device. The Bonsai workflow will terminate with a runtime error that describes an "erroneous write command". Correct the value, then restart the workflow.

## Configure the LEDs

Each **TAG DETECTED** LED has a duration register for the time the notification lasts, and a period register for how fast the LED blinks during that time (e.g. [`TopLedDuration`] and [`TopLedPeriod`] for `TopLed`). By default, both LEDs blink with a period of 100 ms for 500 ms.

:::workflow
![Configure the LEDs](../workflows/configurenotifications-leds.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `F`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedDurationPayload`.
    - `TopLedDuration` - Set the duration of the notification in ms (e.g. `1000`). Valid values start at 2 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `TopLedPeriodPayload`.
    - `TopLedPeriod` - Set the blink period in ms (e.g. `200`). Valid values start at 2 ms, in multiples of 2 ms.
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>F</kbd> to configure the LED, then bring a tag close to the RFID module. The LED on the side of the RFID module blinks more slowly and for longer than the LED on the other side.

> [!NOTE]
> To configure the other LED, select [`BottomLedDuration`] and [`BottomLedPeriod`] under the `Payload` property in the [`CreateMessage`] operators.

> [!TIP]
> The LED is on for the first half of each blink period. To keep the LED steadily on for the whole notification instead of blinking, set the period to more than twice the duration.

## Trigger notifications

The [`HardwareNotificationsTrigger`] register plays the selected notifications immediately, without a tag being detected. Use it to test the notification settings, or to play the buzzer and LEDs as a cue from Bonsai.

:::workflow
![Trigger notifications](../workflows/configurenotifications-trigger.bonsai)
:::

- Insert a [`KeyDown`] operator and set the `Filter` property to `G`.
- Insert a [`CreateMessage`] operator and configure the following properties:
    - `Payload` - Select `HardwareNotificationsTriggerPayload`.
    - `HardwareNotificationsTrigger` - Enter the notifications to trigger (e.g. `Buzzer, TopLed, BottomLed`).
- Insert a [`MulticastSubject`] operator named `RfidReader Commands`.

Run the workflow and press <kbd>G</kbd>. The buzzer sounds and both LEDs blink with the configured settings.

> [!NOTE]
> [`HardwareNotificationsTrigger`] plays the notifications listed in the command, even if they are disabled in [`HardwareNotificationsState`].

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`KeyDown`]: xref:Bonsai.Windows.Input.KeyDown
[`Device`]: xref:Harp.RfidReader.Device
[`CreateMessage`]: xref:Harp.RfidReader.CreateMessage
[`MulticastSubject`]: xref:Bonsai.Expressions.MulticastSubject
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`HardwareNotificationsTrigger`]: xref:Harp.RfidReader.HardwareNotificationsTrigger
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`BuzzerDuration`]: xref:Harp.RfidReader.BuzzerDuration
[`TopLedDuration`]: xref:Harp.RfidReader.TopLedDuration
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
[`BottomLedDuration`]: xref:Harp.RfidReader.BottomLedDuration
[`BottomLedPeriod`]: xref:Harp.RfidReader.BottomLedPeriod
