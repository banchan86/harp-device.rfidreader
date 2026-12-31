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

**Q: There is a delay between a tag entering or leaving the detection area and its detection event.**

A: Inbound and outbound detection events are not reported equally fast, because the RFID module signals a tag entering the detection area sooner than a tag leaving it.

- Inbound detection events are reported as soon as the RFID module has read the tag. For EM4001 tags, the timestamp marks the moment the tag entered the detection area. For ISO 11785 tags, it marks the moment the device finished receiving the ID from the RFID module, which is slightly later.
- Outbound detection events can be reported up to about 1 s after the tag has left. For EM4001 tags, the RFID module keeps signaling that the tag is in range for a short time after it has left. For ISO 11785 tags, the RFID module does not signal that the tag has left, so the device reports the outbound detection event once the tag has not been read for 1 s.

When timing matters, use the timestamp of the inbound detection event. If you need to know precisely when a tag leaves, combine the RFID Reader with a faster sensor at the same location, such as an infrared beam break.

> [!WARNING]
> **TODO**: Measure the delay of inbound and outbound detection events on the device for both tag types, and replace the approximate figures above. The 1 s for ISO 11785 tags is the timeout in the candidate firmware v1.5 and may change before release.

**Q: The buzzer stays silent, or a TAG DETECTED LED stays off, when a tag is detected.**

A: One possible reason is that the notification is not enabled, or that its duration is set below 2 ms (refer to the [Configure notifications](configure-notifications.md) article). The LEDs also stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
