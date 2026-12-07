# Ports and connections

This article covers the ports on the RFID Reader device, as well as how to mount the reader module and connect the device to external devices.

## Ports

![RFID Reader device, component side](../images/device-front.jpg){width=350} ![RFID Reader device, reader module side](../images/device-back.jpg){width=350}

*<small>Left: component side. Right: reader module side. The photos show hardware v1.2, which has a different USB connector.</small>*

**USB (USB-C)** - This port powers the device and connects it to the control computer running [Bonsai](bonsai.md). No other power supply is needed.

**Reader module socket** - These two rows of sockets, next to the USB connector, hold the [reader module](./peripherals/reader-module.md).

**OUT0 (Screw Terminal)** - This general-purpose 5 V digital output can be used to communicate with external devices. The terminal marked **+** carries the signal and the terminal marked **G** is ground. The output is represented as `DO0` in Bonsai and can be [set, cleared and pulsed](control-digital-output.md), including automatically when a tag is detected.

**OUT0 (LED)** - This LED is on while the digital output is high.

**TAG DETECTED (LED)** - These two notification LEDs, one on each side of the board, [blink](configure-notifications.md) when a tag is detected. The LED on the reader module side is represented as `TopLed` in Bonsai, and the LED on the component side as `BottomLed`.

**Buzzer** - This onboard buzzer [sounds](configure-notifications.md) when a tag is detected.

**STATE** - This status LED cycles on and off with a period of:
- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**PDI** - This unpopulated header is used to program the microcontroller during production. It is not needed to [update the firmware](installation.md#firmware-update).

> [!NOTE]
> The **OUT0** and **TAG DETECTED** LEDs only light up while the visual indicators of the device are enabled, which is set with the `VisualIndicators` property of the [`Device`] operator in Bonsai.

> [!NOTE]
> The device has no clock input, so it cannot be synchronized to a [Harp](https://harp-tech.org/articles/about.html) clock generator. Refer to the [timestamp alignment](ports-connections.md?tabs=timestamp-alignment#connections) section to align its data with other devices.

## Connections

# [Reader module](#tab/reader-module)

![Reader module mounted on the device](../images/device-back-with-mounted-peripheral-.jpg){width=450}

1. Disconnect the USB cable from the device.
2. Hold the [reader module](./peripherals/reader-module.md) over the socket with its pins facing the board. The two rows of pins have different lengths, so the module only fits in one orientation.
3. Press the module down until it is fully seated in both rows of sockets.
4. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

The antenna is inside the reader module. Present the [tags](./peripherals/tags.md) to the top face of the module, and keep the module away from metal surfaces and enclosures as they reduce the read range.

# [Digital output](#tab/digital-output)

1. Wire the **+** terminal of the **OUT0** screw terminal to the external device's digital input. Check that the input is compatible with the 5 V signal from the RFID Reader device.
2. Connect the external device's ground to the **G** terminal.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

> [!NOTE]
> The output is a logic-level signal that is meant for the digital inputs of other devices. To switch a load such as a solenoid valve or a motor, use the output to control an external driver or relay.

# [Timestamp alignment](#tab/timestamp-alignment)

The RFID Reader device timestamps its events on its own clock. To align them with data from other devices, connect the digital output to a device that records on the common timeline, for instance a digital input of a synchronized Harp device.

1. Wire the **+** terminal of the **OUT0** screw terminal to a 5 V digital input of the other device.
2. Connect the ground of the other device to the **G** terminal.
3. Refer to the [Pulse output on tag detection](control-digital-output.md#pulse-output-on-tag-detection) section to pulse the output every time a tag is detected.
4. Refer to the [Visualize output events](control-digital-output.md#visualize-output-events) section to read the timestamp of each pulse on the clock of the RFID Reader device.

Each pulse is then recorded on both clocks, as an output event on the RFID Reader device and as an input event on the other device. Matching the two gives the offset between the clocks.

---

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
