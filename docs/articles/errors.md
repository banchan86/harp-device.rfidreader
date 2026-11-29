# Errors

This article covers how to resolve common errors on the RFID Reader.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist."**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader can be opened at one time. Check that multiple instances of Bonsai are not running. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: A tag is close to the reader, but no detection event arrives.**

A: One possible reason is that the device is matching specific tags, in which case all other tags are ignored. Check that the tag ID registers are 0, as described in the [Match tags](match-tags.md) article. Otherwise, check that the tag is a [compatible type](device.md#specs), and bring it closer to the reader module on the top side of the board.

**Q: The buzzer does not sound, or the detection LEDs do not blink, when a tag is detected.**

A: One possible reason is that the notification is disabled, or that its duration is below 2 ms. Refer to the [Configure notifications](configure-notifications.md) article to enable it. The detection LEDs also stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`.

**Q: The digital output does not pulse when a tag is detected.**

A: The pulse on detection is disabled at power-up. Refer to the [Control digital output](control-digital-output.md) article to set its duration. While the device is matching specific tags, the output pulses with the duration set for the matching tag instead, as described in the [Match tags](match-tags.md) article.

**Q: No outbound detection event arrives when an ISO 11785 tag moves away from the reader.**

A: The device reports outbound detection events for EM4001 tags only.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
