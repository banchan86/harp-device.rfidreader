# Errors

This article covers how to resolve common errors on the RfidReader device.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist".**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RfidReader device can be opened at one time. Check that multiple instances of Bonsai are not running at the same time, and that no other program is using the port. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Workflow errors

**Q: Running the workflow a second time throws an error that the data file already exists.**

A: The [`MessageWriter`] operator does not replace an existing file by default. Change its `FileName` property, set its `Suffix` property to `Timestamp` so that every run gets its own file, or set its `Overwrite` property to `True` if the previous data is not needed.

## Device errors

**Q: A tag is not detected.**

A: Check each of the following:

- The [RFID module](./peripherals/rfid-module.md) is fully seated in its sockets (see the [connections](ports-connections.md?tabs=rfid-module#connections) article).
- The [tag](./accessories/tags.md) matches the module: the ID-12LA reads EM4001-compatible tags and the ID-12LA-ISO reads ISO 11785 tags.
- The tag is close enough to the face of the module. Try turning the tag, as the read range depends on its orientation, and keep metal away from the module.
- [Tag matching](match-tags.md) is not in use. While any of the match registers holds an ID, every other tag is ignored.

**Q: Tag arrivals are reported, but departures are not.**

A: Departures are only reported with the ID-12LA module. The device does not report the departure of a tag with the ID-12LA-ISO module.

**Q: The TAG DETECTED or OUT0 LEDs do not light.**

A: The LEDs are switched off when the `VisualIndicators` property of the [`Device`] operator is set to `Off`. For the **TAG DETECTED** LEDs, also check that `TopLed` and `BottomLed` are selected in the [`HardwareNotificationsState`] register, as described in [Configure notifications](configure-notifications.md#enable-notifications).

**Q: How do I synchronize the RfidReader with other Harp devices?**

A: The RfidReader device has no Harp clock input, so its timestamps cannot be synchronized with a Harp clock generator. To place tag detections on the timeline of other Harp devices, pulse the digital output on every detection and record it on a synchronized device, as described in the [connections](ports-connections.md?tabs=synchronization#connections) article.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`HardwareNotificationsState`]: xref:Harp.RfidReader.HardwareNotificationsState
