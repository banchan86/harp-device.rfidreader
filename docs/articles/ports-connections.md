# Ports and connections

This article will cover the ports and status indicators on the RFID Reader, as well as how to connect the device to the computer and to external devices.

## Ports

[placeholder - rfidreader-devicepinout.svg]{width=600}

**USB (USB-C)** - This port powers the device and connects it to the computer running [Bonsai](bonsai.md).

**Digital output (Screw Terminal)** - This two-position connector on the bottom side of the board carries the digital output on the **+** terminal and ground on the **G** terminal. The output is a 5 V logic signal intended for the digital input of an external device, not for driving loads. Refer to the [Control digital output](control-digital-output.md) article to use it in Bonsai.

**RFID module** - The module on the top side of the board contains the antenna. Hold a tag over it to have the tag detected. Refer to the [Detect tags](detect-tags.md) article to read tags in Bonsai.

> [!NOTE]
> The RFID Reader has no Harp clock input. Its timestamps come from the device's own clock and are not synchronized to a Harp clock generator.

> [!WARNING]
> **TODO**: Confirm on a v1.3 board that the USB port, the output LED, and the state LED carry no printed labels, and that the screw terminal is marked **+** and **G**.

## Indicator lights

**State** - This LED on the bottom side of the board cycles on and off with a period of:

- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**TAG DETECTED** - This LED on the top side of the board blinks when a tag is detected. It is the top LED of the [notifications](configure-notifications.md).

**Bottom detection LED** - This LED on the bottom side of the board blinks when a tag is detected. It is the bottom LED of the [notifications](configure-notifications.md).

**Output LED** - This LED next to the screw terminal lights while the digital output is high.

All four LEDs are red. The detection and output LEDs stay off while the visual indicators of the device are disabled.

## Connections

# [Power and PC](#tab/powerandpc)

[placeholder - connection-powerandpc.svg]{width=450}

1. Connect the USB port to the computer with a USB-C cable. The RFID Reader is powered through this cable and needs no other supply.

# [Digital output](#tab/digitaloutput)

[placeholder - connection-digitaloutput.svg]{width=450}

1. Connect the **+** terminal of the screw terminal to a digital input on the external device. The signal is 5 V when high, so check that the input accepts 5 V.
2. Connect the **G** terminal to the ground of the external device.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

---

[!INCLUDE [](../includes/version-footer.md)]
