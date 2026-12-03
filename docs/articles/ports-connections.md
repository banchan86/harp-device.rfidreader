# Ports and connections

This article covers the ports on the RfidReader device, as well as how to connect the device to peripherals and external devices.

## Ports

![Harp RfidReader device pinout](../images/device-pinout.jpg){width=700}

*<small>Left: side with the buzzer and digital output. Right: side with the RFID module socket. Hardware v1.2 is shown.</small>*

**USB** - This port powers the RfidReader device and connects it to the control computer running [Bonsai](bonsai.md). The connector is USB-C from hardware v1.3 onwards.

**RFID module socket (2 mm Pin Sockets)** - These two rows of pin sockets hold the [RFID module](./peripherals/rfid-module.md), which contains the antenna that reads the [tags](./peripherals/rfid-tags.md).

**OUT0 (Screw Terminal)** - This connector carries the 5 V digital output and one ground connection. The terminal marked with a diamond (**◆**) is the output signal and the terminal marked **G** is ground. The output can be [set, cleared and pulsed](control-digital-output.md) from Bonsai, or pulsed by the device itself when a tag is detected.

**OUT0 (LED)** - This LED is on while the digital output is high.

**TAG DETECTED** - These two LEDs, one on each side of the board, blink when a tag is detected. The LED on the side of the RFID module is represented as `TopLed` in Bonsai, and the LED on the side of the buzzer as `BottomLed`. The duration and blink period of each LED are [configurable](configure-notifications.md).

**Buzzer** - The buzzer sounds when a tag is detected. The frequency and duration of the tone are [configurable](configure-notifications.md).

**STATE** - This status LED cycles on and off with a period of:
- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**PDI** - This unpopulated header is used to program the microcontroller during manufacturing. It is not needed to operate the device or to [update the firmware](installation.md#firmware-update).

> [!NOTE]
> The RfidReader device does not have a [Harp synchronization clock](https://harp-tech.org/protocol/SynchronizationClock.html) input, so its timestamps are not synchronized with other Harp devices. To align tag detections with the rest of the experiment, record the digital output on a synchronized device as described in the [event alignment](./ports-connections.md?tabs=event-alignment#connections) connection.

## Connections

# [RFID module](#tab/rfid-module)

![RFID module mounted on the device](../images/device-back-with-mounted-peripheral-.jpg){width=450}

1. Disconnect the USB cable from the device.
2. Hold the [RFID module](./peripherals/rfid-module.md) over the side of the board with the pin sockets, with its labelled face pointing away from the board. The module only fits one way: the row of five pins goes into the 5-position socket, and the row of six pins goes into the 7-position socket.
3. Press the module down evenly until all the pins are seated in the sockets.
4. Connect the USB cable to the computer.
5. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

> [!NOTE]
> The antenna is inside the module. Keep metal parts away from the module when mounting the device in a setup, as nearby metal detunes the antenna and reduces the read range.

# [Digital output](#tab/digital-output)

1. Wire the **OUT0** terminal marked with a diamond (**◆**) to the external device's digital input. Check that the input is compatible with the 5 V signal from the RfidReader device.
2. Connect the external device's ground to the **OUT0** terminal marked **G**.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

> [!NOTE]
> The digital output is a logic-level signal for communicating with external devices. To switch a load such as a solenoid valve or a motor, use the signal to control a driver or relay module with its own power supply.

# [Event alignment](#tab/event-alignment)

To record tag detections on the clock of a synchronized Harp device, such as the [Harp Behavior](https://harp-tech.org/device.behavior/):

1. Wire the **OUT0** terminal marked with a diamond (**◆**) to a 5 V digital input of the synchronized device (e.g. **DI3** on the **Input** connector of the Harp Behavior).
2. Connect a **GND** pin of the synchronized device to the **OUT0** terminal marked **G**.
3. Refer to the [Pulse on tag detection](control-digital-output.md#pulse-on-tag-detection) section to pulse the output every time a tag is detected. The rising edge of each pulse is then timestamped by both devices and can be used to align their data.

---

[!INCLUDE [](../includes/version-footer.md)]
