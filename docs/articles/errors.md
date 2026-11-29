# Errors

This article covers how to resolve common errors on the RFID Reader.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist."**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader can be opened at one time. Check that multiple instances of Bonsai are not running. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Logging errors

**Q: Running the workflow a second time throws an error that the log file already exists.**

A: The [`MessageWriter`] operator does not replace an existing file. Set its `Suffix` property (e.g. `Timestamp`) so that every run writes a new file, or enable its `Overwrite` property. Refer to the [Logging and analysis](logging-analysis.md) article for more on logging.

## Device errors

**Q: No detection event arrives when a tag is presented to the reader.**

A: One possible reason is that a tag ID is set for matching. While any match register holds an ID, only tags with a matching ID are reported; set the match registers back to `0` as described in the [Detect tags](detect-tags.md#filter-tags-by-id) article. Otherwise, check that the tag is of a [compatible type](device.md#key-features) and bring it closer to the RFID module.

**Q: A tag is reported, but the buzzer or the LEDs do not react.**

A: The notifications that start on detection are selected in the [`HardwareNotificationsState`] register, and a notification with a duration below 2 ms is turned off. Refer to the [Configure notifications](configure-notifications.md) article to enable them again. If only the LEDs stay off, check that the `VisualIndicators` property of the [`Device`] operator is set to `On`.

**Q: The inbound detection visualizer shows a `0` although no tag was presented.**

A: The [`Device`] operator reads every register when the workflow starts, and [`InboundDetectionId`] holds `0` while no tag is in range. Disable the `DumpRegisters` property of the [`Device`] operator if this value gets in the way.

**Q: No event arrives when a tag leaves the reader.**

A: The RFID Reader reports [`OutboundDetectionId`] events for 125 kHz EM4001 tags. A reader fitted with the ISO 11785 module reports inbound detections only.

**Q: Bonsai shows an error after a buzzer frequency or LED period is sent.**

A: The device rejects a [`BuzzerFrequency`] outside the range from 200 to 15000 Hz, and a [`TopLedPeriod`] or [`BottomLedPeriod`] below 2 ms. Send a value inside the range.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`BottomLedPeriod`]: xref:Harp.RfidReader.BottomLedPeriod
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
[`Device`]: xref:Harp.RfidReader.Device
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`OutboundDetectionId`]: xref:Harp.RfidReader.OutboundDetectionId
[`TopLedPeriod`]: xref:Harp.RfidReader.TopLedPeriod
