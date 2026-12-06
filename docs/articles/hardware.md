# Hardware overview

The device is a single board with parts on both sides. This page names the sides the way the photos do: the **front** carries the microcontroller, and the **back** carries the USB connector and the reader module.

## Front

![Front of the board, with the microcontroller, screw terminal and buzzer](../images/device-front.jpg){width=420}

| Part | Marking | Purpose |
|-|-|-|
| Screw terminal | `+` and `G` | [Digital output](digital-output.md). `+` is the signal and `G` is ground. |
| Output LED | `OUT0` | Lit while the digital output is high. |
| Buzzer | `SP1` | Sounds the detection [notification](notifications.md). |
| Detection LED | `TAG DETECTED` | Blinks on detection. The registers call it the **bottom** LED. |
| State LED | `STATE` | Shows the Harp operation state of the device. |

## Back

![Back of the board, with the USB connector and the sockets for the reader module](../images/device-back.jpg){width=420}

| Part | Marking | Purpose |
|-|-|-|
| USB connector | | Power and communication with the computer. |
| Module sockets | | Two rows of 2 mm pitch sockets, with five and seven positions, that hold the reader module. |
| Detection LED | `TAG DETECTED` | Blinks on detection. The registers call it the **top** LED. |
| Programming header | `PDI` | Unpopulated footprint used to program the microcontroller. |

The register names **top** and **bottom** describe the board lying with the reader module facing up: the top LED is next to the module, and the bottom LED is on the opposite side.

All four LEDs are red. The three detection and output LEDs stay off while the visual indicators of the device are disabled, as described in [Notifications](notifications.md#visual-indicators).

## Reader module

The antenna and the RFID front end are inside a separate module from ID-Innovations that plugs into the sockets on the back of the board.

![Reader module seen from the top](../images/peripheral-front.jpg){width=260}
![Reader module seen from the pin side](../images/peripheral-back.jpg){width=260}

The module has five pins along one edge and six along the other, so it can only be inserted one way round. When mounted, it covers most of the back of the board:

![Board with the reader module mounted](../images/device-back-with-mounted-peripheral-.jpg){width=420}

Tags are read through the flat face of the module. [Compatible tags](tags.md) lists the module types the firmware supports and the tags each one reads.

## Connections

### USB

The USB connector powers the board and carries all communication. The computer sees the device as a serial (COM) port. Hardware v1.3 has a USB-C connector, and the photos on this page show v1.2, which has a different connector.

The board has no Harp clock input. Its timestamps come from its own clock and cannot be synchronized by hardware to other Harp devices.

### Digital output

The two-position screw terminal carries one digital output, `OUT0`, and ground. The output is a 5 V logic signal driven by a buffer supplied from USB power. Use it to signal other equipment, not to power a load.

| Terminal | Signal |
|-|-|
| `+` | `OUT0`, 0 V when low and 5 V when high |
| `G` | Ground |

## Dimensions and mounting

| Dimension | Value |
|-|-|
| Board outline | 45.0 mm × 26.5 mm |
| Board thickness | 1.6 mm |
| Mounting holes | Four, 2.6 mm in diameter |
| Mounting hole spacing | 32.0 mm × 21.0 mm |
| Reader module footprint | 26.4 mm × 25.3 mm |
| Height of the reader module above the board | 11.2 mm |
| Height of the screw terminal below the board | 10.0 mm |

The full drawing is in the repository: [mechanical dimensions (PDF)](https://github.com/harp-tech/device.rfidreader/blob/main/Hardware/Mechanical/Dimensions_v1.2/harp%20rfid%20reader%20-%20mechanical%20dimensions.pdf).

> [!TIP]
> Keep metal away from the face of the reader module when you design a mount. Metal close to the antenna shortens the read range.

## Design files

The KiCad project, the bill of materials and the manufacturing files are in the [`Hardware`](https://github.com/harp-tech/device.rfidreader/tree/main/Hardware) folder of the repository. The firmware source is in the [`Firmware`](https://github.com/harp-tech/device.rfidreader/tree/main/Firmware) folder.
