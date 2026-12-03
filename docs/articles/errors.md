# Errors

This article covers how to resolve common errors on the RFID Reader.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist."**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader can be opened at one time. Check that multiple instances of Bonsai are not running. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: No detection event arrives when a tag is held close to the RFID module.**

A: One possible reason is that the tag does not match the [RFID module](device.md#rfid-modules): a 125 kHz module reads EM4001 tags only, and a 134.2 kHz module reads ISO 11785 tags only. Another is that the device is matching tags, in which case it ignores every tag that is not in a match slot (refer to the [Match tags](match-tags.md) article). Also check that the RFID module is fully seated in its [sockets](ports-connections.md?tabs=rfidmodule#connections).

**Q: The device detected a matched tag once, and no tag has been detected since.**

A: With firmware v1.4, the device stops detecting tags after the first detection of a matched tag. Reset the device, for instance by reconnecting the **USB** cable. Refer to the [Match tags](match-tags.md) article for details.

**Q: An ISO 11785 tag produces a stream of inbound detection events, and no outbound detection event when it is removed.**

A: This is how the device reports ISO 11785 tags: inbound detection events repeat for as long as the tag stays in the detection area, and outbound detection events are reported for EM4001 tags only. Refer to the [Detect tags](detect-tags.md) article for details.

**Q: The buzzer stays silent, or a TAG DETECTED LED stays off, when a tag is detected.**

A: One possible reason is that the notification is not enabled, or that its duration is set below 2 ms (refer to the [Configure notifications](configure-notifications.md) article). The LEDs also stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
