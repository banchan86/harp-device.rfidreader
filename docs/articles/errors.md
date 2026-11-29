# Errors

This article covers how to resolve common errors on the RFID Reader.

## COM port errors

**Q: In Bonsai, running the workflow throws an error "The port `ComX` does not exist."**

A: Either the wrong communications port in the `PortName` property in [`Device`] was selected, or the [USB](ports-connections.md) cable is not properly connected. Try selecting a different communications port and checking the connection.

**Q: Running the Bonsai workflow throws an error "Access to the port `ComX` is denied".**

A: Only one interface connection to the RFID Reader can be opened at one time. Check that multiple instances of Bonsai are not running. Sometimes, the port can also be locked by a program that did not terminate correctly; restarting the computer fixes it.

## Device errors

**Q: A tag held over the RFID module is not reported.**

A: One possible reason is that the tag is not a type the fitted RFID module reads. The ID-12LA module reads 125 kHz tags, and ISO 11784/5 tags need the ID-12LA-ISO module. Another possible reason is that the device is set to report selected tags only. Refer to the [Match tags](match-tags.md) article to clear the match slots. Also try holding the tag closer to the module, since small tags read at shorter distances.

**Q: Tags are reported, but the buzzer stays silent or the detection LEDs do not blink.**

A: One possible reason is that the notification has been disabled, or its duration set below 2 ms. Refer to the [Configure notifications](configure-notifications.md) article to enable it again. If only the LEDs are affected, check that the `VisualIndicators` property of the [`Device`] operator is set to `On`.

**Q: No event is reported when a tag leaves the detection area.**

A: Outbound detection events are reported only for 125 kHz tags read with the ID-12LA module. Refer to the [Detect tags](detect-tags.md) article to find out more.

**Q: The digital output stays high after a pulse was expected to end.**

A: One possible reason is that the output was set high directly before the pulse, or that a pulse width of 0 was written while a pulse was running. Refer to the [Control digital output](control-digital-output.md) article to set the output low.

**Q: The external device does not register the pulse on the digital output.**

A: The digital output is designed for high-impedance logic inputs that accept 5 V. Check that the **G** terminal is connected to the ground of the external device, as described in the [connections](ports-connections.md?tabs=digitaloutput#connections) article.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
