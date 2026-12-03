# Ports and connections

This article will cover the ports and status indicators on the RFID Reader, as well as how to connect the device to its RFID module and to external devices.

## Ports

[placeholder - rfidreader-devicepinout.svg]{width=600}

**USB (USB-C)** - This port powers the device and connects it to the computer running [Bonsai](bonsai.md).

**RFID module (Pin Sockets)** - These two sockets hold the plug-in [RFID module](device.md#rfid-modules), which contains the antenna that reads the tags.

**OUT0 (Screw Terminal)** - This connector carries the digital output of the device, a 5 V logic signal on the **+** terminal with its ground on the **G** terminal. The output is designed for the digital inputs of external devices, not for powering loads. Refer to the [Control digital output](control-digital-output.md) article to use it.

> [!WARNING]
> **TODO**: Verify the names printed on hardware v1.3 for the ports and LEDs. In the design files, only **TAG DETECTED** (next to the top LED), **+**, and **G** are printed as names. The other parts carry reference designators: `J1` for the USB port, `J2` for the **OUT0** connector, `D3` for the **STATE** LED, `D4` for the **OUT0** LED, and `D1` for the bottom **TAG DETECTED** LED.

## Indicator lights

**STATE** - The LED cycles on and off with a period of:

- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**TAG DETECTED** - These two LEDs blink when a tag is detected. The top LED is on the side of the board that holds the RFID module, and the bottom LED is on the side that holds the **OUT0** connector. Refer to the [Configure notifications](configure-notifications.md) article to change how they blink.

**OUT0** - This LED is lit while the digital output is high.

The board also has a buzzer that sounds when a tag is detected.

> [!NOTE]
> The **TAG DETECTED** and **OUT0** LEDs stay off while the visual indicators of the device are disabled, which is set by the `VisualIndicators` property of the [`Device`] operator in Bonsai.

## Connections

# [Power and PC](#tab/powerandpc)

![Power and PC](../images/connection-powerandpc.svg){width=600}

1. Connect the **USB** port to the computer with a USB-C cable. The RFID Reader is powered through this cable and does not need a separate power supply.

# [RFID module](#tab/rfidmodule)

[placeholder - connection-rfidmodule.svg]{width=600}

1. Disconnect the **USB** cable from the computer.
2. Align the pins of the RFID module with the two sockets on the board, then press the module in until it is fully seated.
3. Reconnect the **USB** cable.
4. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

# [Digital output](#tab/digitaloutput)

![Digital output](../images/connection-digitaloutput.svg){width=600}

1. Wire the **+** terminal of the **OUT0** connector to a digital input on the external device. The output is a 5 V logic signal, so check that the input accepts 5 V.
2. Wire the **G** terminal to the ground of the external device.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

---

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
