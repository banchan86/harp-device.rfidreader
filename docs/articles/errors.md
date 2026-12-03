# Errors

This article covers how to resolve common errors on the RfidReader device.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist".**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RfidReader device can be opened at one time. Check that multiple instances of Bonsai are not running at the same time. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: No detection events arrive when a tag is brought close to the device.**

A: Check each of the following:

- The [RFID module](ports-connections.md?tabs=rfid-module#connections) is fully seated in its socket.
- The tag is compatible with the module that is mounted. The ID-12LA only reads EM4001 compatible tags and the ID-12LA-ISO only reads ISO 11785 FDX-B tags, as described in [RFID tags](./peripherals/rfid-tags.md).
- The tag passes close enough to the module. Small tags such as glass capsules have a much shorter read range than cards, and metal parts near the module reduce the range further.
- No [match IDs](match-tags.md) are set. Once any match ID is set, tags that are not in the match list are ignored. Write `0` to all four match ID registers to detect every tag.

**Q: A tag is only detected once, even though it stays next to the device.**

A: This is the expected behavior. A tag is reported when it enters the detection area, and it has to leave the area before it can be reported again.

**Q: Outbound detection events are missing.**

A: One possible reason is that the ID-12LA-ISO module is mounted, as [outbound detections](detect-tags.md#visualize-outbound-detections) are only reported with the ID-12LA module.

**Q: Tags are detected, but the buzzer or the LEDs do not respond.**

A: The notifications might be disabled in the [`HardwareNotificationsState`] register; see [Enable notifications](configure-notifications.md#enable-notifications) to enable them again. The LEDs also stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`.

**Q: The digital output does not pulse when a tag is detected.**

A: The pulse on detection is disabled by default. Set its duration as described in [Pulse on tag detection](control-digital-output.md#pulse-on-tag-detection). If [match IDs](match-tags.md) are set, the duration in [`AnyTagIdPulseWidth`] is not used, and the output is pulsed with the duration assigned to the matched tag instead (see [Pulse on matched tags](control-digital-output.md#pulse-on-matched-tags)).

**Q: The workflow stops with a runtime error that describes an "erroneous write command".**

A: The device rejected a command because its value is outside the valid range. This happens when [`BuzzerFrequency`] is set outside 200–15000 Hz, or when the blink period of an LED is set below 2 ms. Correct the value, then restart the workflow.

**Q: The timestamps of the RfidReader device do not line up with the timestamps of other Harp devices.**

A: The RfidReader device has no synchronization clock input, so it cannot be synchronized with a Harp clock generator. Record its digital output on a synchronized device to align the data, as described in the [event alignment](ports-connections.md?tabs=event-alignment#connections) connection.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
[`AnyTagIdPulseWidth`]: xref:Harp.RfidReader.AnyTagIdPulseWidth
[`BuzzerFrequency`]: xref:Harp.RfidReader.BuzzerFrequency
