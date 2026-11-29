# Errors

This article covers how to resolve common errors on the RFID Reader device.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist".**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader device can be opened at one time. Check that multiple instances of Bonsai are not running at the same time. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: A tag is held over the device, but no detection event arrives in Bonsai.**

A: One possible reason is that a [match ID](match-tags.md) is set, as the device then ignores every tag that is not on the list. Write `0` to the four match registers to report every tag again.

Also check that the tag is a 125 kHz tag of a [supported type](device.md#specs), and bring it closer to the antenna module or rotate it, as the read range depends on the size and orientation of the tag. Cards and tags that work at other frequencies (e.g. 13.56 MHz NFC cards) cannot be read.

**Q: The buzzer does not play or the LEDs do not blink when a tag is detected.**

A: Check which notifications are enabled in the [`HardwareNotificationsState`](configure-notifications.md#enable-notifications) register. The LEDs also stay off while the `VisualIndicators` property in [`Device`] is set to `Off`.

**Q: There are no outbound detection events when a tag leaves the device.**

A: [Outbound detections](detect-tags.md#visualize-outbound-detections) are only reported for EM4001 tags. ISO 11785 tags produce an inbound detection event only.

**Q: The Bonsai workflow terminates with a runtime error that describes an "erroneous write command".**

A: The device rejected a command because its value is outside the valid range of the register, such as a [buzzer frequency](configure-notifications.md#configure-buzzer) outside 200–15000 Hz or an [LED blink period](configure-notifications.md#configure-leds) below 2 ms. Correct the value, then restart the workflow.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
