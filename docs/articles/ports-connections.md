# Ports and connections

This article will cover the ports and status indicators on the RFID Reader, as well as how to connect the device to the computer and to external devices.

## Ports

[placeholder - rfidreader-devicepinout.svg]{width=600}

**USB (USB-C)** - This port connects the device to the computer running [Bonsai](bonsai.md). The device is also powered through this port.

**+, G (Screw Terminal)** - The digital output of the device, on the bottom side of the board. The **+** terminal carries a 5 V logic signal and the **G** terminal is ground. The output is designed for the digital inputs of external devices. Refer to the [Control digital output](control-digital-output.md) article to use it.

The RFID reader module on the top side of the board contains the antenna. Tags are detected when they come close to the module. Refer to the [Detect tags](detect-tags.md) article to read tags.

## Indicator lights

**STATE** - This LED, on the bottom side of the board, cycles on and off with a period of:

- 2 seconds when it's communicating with Bonsai
- 4 seconds when in standby
- 100 milliseconds when a catastrophic error occurs

**TAG DETECTED** - This LED, on the top side of the board, blinks when a tag is detected.

The bottom side of the board has two more LEDs. One blinks when a tag is detected, like the **TAG DETECTED** LED. The other, next to the screw terminals, turns on while the digital output is high.

A buzzer on the bottom side of the board also sounds when a tag is detected. Refer to the [Configure notifications](configure-notifications.md) article to change or disable the buzzer and the detection LEDs.

> [!WARNING]
> **TODO**: Confirm the observed behavior of the **STATE** LED and of the detection and output LEDs on the device.

## Connections

# [Power and PC](#tab/powerandpc)

[placeholder - connection-powerandpc.svg]{width=450}

1. Connect the **USB** port to the computer with a USB-C cable. The device is powered through this connection.

# [Digital output](#tab/digitaloutput)

[placeholder - connection-digitaloutput.svg]{width=450}

1. Connect the **+** terminal to a digital input on an external device. The output is a 5 V logic signal, so check that the input accepts 5 V.
2. Connect the **G** terminal to the ground of the external device.
3. Refer to the [Control digital output](control-digital-output.md) article to control the output in Bonsai.

---

[!INCLUDE [](../includes/version-footer.md)]
