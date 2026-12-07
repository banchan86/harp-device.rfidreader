# Ports and connections

This article covers the ports on the RfidReader device, as well as how to connect the device to the RFID module, tags and external devices.

## Ports

![Harp RfidReader terminal side](../images/device-front.jpg){width=300} ![Harp RfidReader module side](../images/device-back.jpg){width=300}

*<small>Left: terminal side. Right: module side, without the RFID module.</small>*

> [!NOTE]
> The photos show hardware v1.2. From hardware v1.3, the USB connector is a USB-C connector.

**USB (USB-C)** - This port powers the device and connects it to the control computer running [Bonsai](bonsai.md). No other power supply is needed.

**Module sockets (5-pin and 7-pin)** - These two sockets on the module side hold the [RFID module](./peripherals/rfid-module.md), which contains the reader and its antenna.

**OUT0 (Screw Terminal)** - This connector carries the 5 V digital output on the pin marked **+** and a ground connection on the pin marked **G**. The output can be [controlled from Bonsai](control-digital-output.md) or [pulsed by the device](control-digital-output.md#pulse-output-on-tag-detection) when a tag is detected.

**OUT0 (LED)** - This LED on the terminal side is lit while the digital output is high.

**TAG DETECTED** - These two LEDs, one on each side of the board, blink when a tag is detected. The LED on the module side is the top LED and the LED on the terminal side is the bottom LED in the [notification settings](configure-notifications.md).

**Buzzer** - The buzzer on the terminal side sounds when a tag is detected. Its frequency and duration are [configurable](configure-notifications.md#configure-buzzer).

**STATE** - This status LED cycles on and off with a period of:
- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**PDI** - These pads are used to program the microcontroller during manufacturing and are not needed to use the device.

> [!NOTE]
> The RfidReader device has no Harp clock input, so its clock cannot be synchronized with a Harp clock generator. To align tag detections with data from other Harp devices, see the "Synchronization" tab below.

## Connections

# [RFID module](#tab/rfid-module)

![RFID module mounted on the device](../images/device-back-with-mounted-peripheral-.jpg){width=450}

1. Disconnect the USB cable from the device.
2. Hold the [RFID module](./peripherals/rfid-module.md) over the module side of the device, with the row of five pins above the 5-pin socket and the row of six pins above the 7-pin socket. One position of the 7-pin socket stays empty.
3. Press the module down evenly until it is fully seated.
4. Reconnect the USB cable.
5. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

> [!NOTE]
> Metal close to the module detunes its antenna and shortens the read range. Keep metal parts of the setup away from the face of the module where possible.

# [Tag](#tab/tag)

![Compatible tag types](../images/accessory-compatible-tag-types.jpg){width=450}

1. Check that the [tag](./accessories/tags.md) matches the RFID module mounted on the device: EM4001-compatible tags for the ID-12LA, and ISO 11785 tags for the ID-12LA-ISO.
2. Bring the tag close to the face of the RFID module.
3. With the default settings, the buzzer sounds and both **TAG DETECTED** LEDs blink when the tag is read.
4. Refer to the [Detect tags](detect-tags.md) article to read the tag ID in Bonsai.

> [!NOTE]
> The read range depends on the size and orientation of the tag. If a tag is not detected, bring it closer and try turning it. Small tags such as glass capsules need to be closer than cards.

# [Digital output](#tab/digital-output)

1. Wire the **+** pin of the **OUT0** screw terminal to the external device's digital input. The input must accept 5 V logic.
2. Wire the **G** pin to the external device's ground.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

> [!NOTE]
> The output is a logic-level signal and is not meant to power loads such as solenoid valves or motors. To switch a load, use the output to control a relay or driver board.

# [Synchronization](#tab/synchronization)

The RfidReader device cannot receive the [Harp synchronization clock](https://harp-tech.org/protocol/SynchronizationClock.html). To place tag detections on the timeline of other Harp devices, record the digital output of the RfidReader on a device that is synchronized:

1. Wire the **+** pin of the **OUT0** screw terminal to a 5 V digital input of a synchronized Harp device, such as **DI3** on the [Harp Behavior](https://harp-tech.org/device.behavior) device.
2. Wire the **G** pin to a ground pin of the same device.
3. Refer to the [Pulse output on tag detection](control-digital-output.md#pulse-output-on-tag-detection) section to pulse the output every time a tag is detected.
4. The synchronized device timestamps each pulse on the shared clock, and the same pulse appears in the RfidReader data as a [digital output event](control-digital-output.md#visualize-output-events).

---

[!INCLUDE [](../includes/version-footer.md)]
