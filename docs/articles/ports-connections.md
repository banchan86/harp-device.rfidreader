# Ports and connections

This article covers the ports and indicators on the RFID Reader device, as well as how to present a tag to the device and connect it to external devices.

## Ports

![Harp RFID Reader device pinout](../images/rfidreader-devicepinout.svg){width=600}

**USB (USB-C)** - This port powers the RFID Reader device and connects it to the control computer running [Bonsai](bonsai.md).

**RFID antenna module** - This module on the top side of the board contains the tag reader and its antenna. Tags are read when they are held over this module.

**TAG DETECTED** - This notification LED on the top side of the board blinks when a tag is detected. It is represented as `TopLed` in Bonsai.

**Bottom LED** - This notification LED on the bottom side of the board also blinks when a tag is detected. It is represented as `BottomLed` in Bonsai.

**Buzzer** - This buzzer on the bottom side of the board plays a tone when a tag is detected. It is represented as `Buzzer` in Bonsai. The tone and the blinking of the two notification LEDs are [configurable](configure-notifications.md).

**STATE** - This status LED cycles on and off with a period of:
- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**Screw terminal** - This connector on the bottom side of the board carries the 5 V digital output **DO0** on the pin marked **+** and a ground connection on the pin marked **G**. The output can be [pulsed](control-digital-output.md) when a tag is detected to communicate with external devices.

**Output LED** - This LED next to the screw terminal is lit while the **DO0** line is high.

> [!NOTE]
> The RFID Reader device has no Harp clock input, so it cannot be synchronized with other [Harp](https://harp-tech.org/articles/about.html) devices through a clock generator. To align its data with another device, record the **DO0** line on a digital input of that device and match the pulses with the [output events](control-digital-output.md#visualize-output-events) reported by the RFID Reader device.

## Connections

# [Tag](#tab/tag)

![Compatible types of tags](../images/rfidreader-tags.jpg){width=350}

1. Connect the **USB** port to the computer. The **STATE** LED starts blinking.
2. Hold the tag over the **RFID antenna module**. With the default settings, the buzzer plays a tone and both notification LEDs blink when the tag is read.
3. Refer to the [Detect tags](detect-tags.md) article to read the tag ID in Bonsai.

> [!NOTE]
> The read range depends on the size and orientation of the tag. If a tag is not detected, bring it closer to the antenna module or rotate it.

# [Digital output](#tab/digital-output)

![Digital output](../images/connection-digitaloutput.svg){width=600}

To connect the digital output to an external device:

1. Wire the **+** pin of the screw terminal to the external device's digital input.
2. Wire the **G** pin of the screw terminal to the external device's ground.
3. Refer to the [Control digital output](control-digital-output.md) article to set and pulse the output in Bonsai.

> [!NOTE]
> The digital output is a 5 V logic signal meant for the digital input of another device. To switch a load such as a valve or a motor, add a driver circuit (e.g. a relay module) between the output and the load.

---

[!INCLUDE [](../includes/version-footer.md)]
