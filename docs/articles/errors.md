# Errors

This article covers how to resolve common errors on the RFID Reader as well as commonly asked questions.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist."**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader can be opened at one time. Check that multiple instances of Bonsai are not running. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: No detection event arrives when a tag is held close to the RFID module.**

A: One possible reason is that the tag does not match the [RFID module](device.md#rfid-modules). Another is that the device is matching tags, in which case it ignores every tag that is not in a match slot (refer to the [Match tags](match-tags.md) article). Also check that the RFID module is fully seated in its [sockets](ports-connections.md?tabs=rfidmodule#connections).

**Q: The device detected a matched tag once, and no tag has been detected since.**

A: With firmware v1.4, the device stops detecting tags after the first detection of a matched tag. Reset the device, for instance by reconnecting the **USB** cable. Refer to the [Match tags](match-tags.md) article for details.

**Q: The buzzer stays silent, or a TAG DETECTED LED stays off, when a tag is detected.**

A: One possible reason is that the notification is not enabled, or that its duration is set below 2 ms (refer to the [Configure notifications](configure-notifications.md) article). The LEDs also stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`.

## Timing notes

**Q: There is a delay between a tag entering or leaving the detection area and its detection event.**

A: Inbound and outbound detection events are not reported equally fast, due to a difference in how the RFID modules signal a tag entering the detection area vs leaving it. There are also differences in how the RFID modules behave between different tag types.

- Inbound detection events are reported as soon as the RFID module has read the tag. For EM4001 tags, the timestamp marks the moment the tag entered the detection area. For ISO 11785 tags, it marks the moment the device finished receiving the ID from the RFID module, which is slightly later.
- Outbound detection events can be reported up to about 1 s after the tag has left. For EM4001 tags, the RFID module keeps signaling that the tag is in range for a short time after it has left, with a mimimum duration of at least 1 s. For ISO 11785 tags, the RFID module reports the tag every 300-700ms, so the device reports the outbound detection event once the tag has not been read with a timeout of 1 s.

In practice, this means that inbound events are reported with a latency of tens of milliseconds, while outbound events can take up to a 1 second to report. If you need more accurate time precision, combine the RFID Reader for identity detection with a faster sensor at the same location, such as an infrared beam break, to report inbound and outbound events.

**Q: How do I synchronize the Harp clock on this device with other Harp devices.**

A: The RFID Reader has no Harp clock input, so its clock cannot be synchronized with a Harp clock generator or with other Harp devices. Detection events are timestamped on the device's own clock, which runs independently. To place detections on the clock of a synchronized Harp device, there are two methods:

- For hardware timestamping on another device clock, connect the **OUT0** connector to a digital input of that device and [pulse the digital output on tag detection](control-digital-output.md#pulse-output-on-tag-detection). The synchronized device then timestamps the start of every pulse on the shared clock. 

- For software timestamping, pair the [tag detection event](./detect-tags.md) in Bonsai with a Harp clock timestamp event stream from another device using the [WithLatestFrom](https://harp-tech.org/articles/message-manipulation.html#timestamping-generic-data) operator.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
