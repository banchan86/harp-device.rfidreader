# Errors

This article covers how to resolve common errors on the RFID Reader device.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist".**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader device can be opened at one time. Check that multiple instances of Bonsai are not running at the same time. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Logging errors

**Q: In Bonsai, running the workflow throws an error "The file `RfidReader_X.bin` already exists".**

A: The folder set in the `FileName` property of the [`MessageWriter`] operator already holds the data of a previous recording, which is not overwritten by default. Set a new folder for each recording, as described in [Logging and analysis](logging-analysis.md#log-data).

## Device errors

**Q: A tag is held close to the reader module, but no detection event arrives.**

A: Check each of the following:

- The [reader module](ports-connections.md?tabs=reader-module#connections) is fully seated in its socket.
- The type of the [tag](./peripherals/tags.md) matches the reader module. The ID-12LA module reads EM4001 tags and the ID-12LA-ISO module reads ISO 11785 tags; neither reads the other type.
- The tag is close enough. Small tags such as glass capsules have to be closer to the reader module than cards.
- [Tag matching](match-tags.md) is not active. When any of the registers [`MatchTagId0`] to [`MatchTagId3`] holds a tag ID, the device ignores every other tag.

**Q: Detection events arrive when a tag enters the reading area, but not when it leaves.**

A: [Outbound detections](detect-tags.md#visualize-outbound-detections) are only reported for EM4001 tags read with the ID-12LA reader module. For ISO 11785 tags, the device only reports inbound detections.

**Q: The buzzer sounds when a tag is detected, but the LEDs stay off.**

A: The LEDs only light up while the visual indicators of the device are enabled. Check that the `VisualIndicators` property of the [`Device`] operator is set to `On`. If it is, check that the LEDs are selected in the [`HardwareNotificationsState`](configure-notifications.md#enable-notifications) register and that their [duration](configure-notifications.md#configure-leds) is at least 2 ms.

**Q: The Bonsai workflow stops with an error that describes an "erroneous write command".**

A: The device rejected a command with a value outside the valid range of the register. On the RFID Reader device, this applies to a [buzzer frequency](configure-notifications.md#configure-buzzer) outside 200 to 15000 Hz and to an [LED blink period](configure-notifications.md#configure-leds) below 2 ms. Correct the value, then restart the workflow.

**Q: How do I synchronize the RFID Reader device with other Harp devices?**

A: The RFID Reader device has no clock input, so it cannot be synchronized to a Harp clock generator and timestamps its events on its own clock. To align its data with other devices, record the digital output on the other device as described in [timestamp alignment](ports-connections.md?tabs=timestamp-alignment#connections).

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`MatchTagId0`]: xref:Harp.RfidReader.MatchTagId0
[`MatchTagId3`]: xref:Harp.RfidReader.MatchTagId3
