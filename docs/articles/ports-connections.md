# Ports and connections

This article will cover the ports and status indicators on the RFID Reader, as well as how to connect the device to the computer and to external devices.

## Ports

![RFID Reader ports and indicators](../images/rfidreader-devicepinout.svg){width=600}

**USB (USB-C)** - This port powers the device and connects it to the computer running [Bonsai](bonsai.md).

**RFID module (Socket)** - The ID-12LA reader module plugs into the two socket strips on the top side of the board and covers most of that side. Its built-in antenna reads a tag when the tag comes into range of the module. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

**+, G (Screw Terminal)** - The digital output of the device, on the bottom side of the board. The **+** terminal carries a 5 V logic signal and the **G** terminal is ground; **G** is the terminal next to the **D4** LED. The output comes from a logic buffer and is designed for the digital input of an external device, not for driving loads. Refer to the [Control digital output](control-digital-output.md) article to use it in Bonsai.

> [!NOTE]
> The RFID Reader has no clock synchronization input. Its timestamps come from the clock of the device itself and cannot be synchronized with a Harp clock generator.

## Indicators

**D3** - This LED on the bottom side shows the state of the device. It cycles on and off with a period of:

- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**TAG DETECTED** - This LED on the top side blinks when a tag is detected.

**D1** - This LED on the bottom side blinks when a tag is detected.

**D4** - This LED on the bottom side is turned on while the digital output is high.

**Buzzer** - The buzzer on the bottom side sounds when a tag is detected.

All four LEDs are red. The **TAG DETECTED**, **D1**, and **D4** LEDs stay off while the `VisualIndicators` property of the [`Device`] operator is set to `Off`. Refer to the [Configure notifications](configure-notifications.md) article to change the buzzer tone and the blink pattern of the detection LEDs, or to turn them off.

## Connections

# [Power and PC](#tab/powerandpc)

![Power and PC](../images/connection-powerandpc.svg){width=600}

1. Connect the **USB** port to the computer with a USB-C cable. The device is powered through this cable.

# [Digital output](#tab/digitaloutput)

![Digital output](../images/connection-digitaloutput.svg){width=600}

1. Wire the **+** terminal to a digital input (5 V logic) on the external device.
2. Wire the **G** terminal to the ground of the external device.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

---

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
