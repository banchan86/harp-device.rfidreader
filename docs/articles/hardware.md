# Hardware

The reader has two parts: the Harp board, and an ID-Innovations RFID reader module that plugs into it. The module contains the antenna and reads the tags. The board powers the module, timestamps each read, and adds a digital output, a buzzer and indicator LEDs.

## Board overview

The top side of the board holds the RFID module and the USB connector. The bottom side holds the microcontroller, the buzzer and the screw terminal. The photos on this page show hardware version 1.2.

| Top side, without the RFID module | Bottom side |
|:-:|:-:|
| ![Top side of the board, without the RFID module](../images/device-back.jpg) | ![Bottom side of the board](../images/device-front.jpg) |

| Element | Marking | Side | Description |
|-|-|-|-|
| USB connector | | Top | Powers the device and connects it to the computer. USB-C on hardware version 1.3, Mini-USB on version 1.2. |
| RFID module sockets | | Top | Two rows of 2 mm sockets that hold the [RFID module](#rfid-module). |
| Top LED | `TAG DETECTED` | Top | Blinks when a tag is detected. |
| Programming header | `PDI` | Top | Not populated. Used to program the microcontroller during manufacture. |
| Screw terminal | `G` `+` | Bottom | The [digital output](#digital-output). |
| Output LED | `OUT0` | Bottom | Lit while the digital output is high. |
| State LED | `STATE` | Bottom | Shows the operation mode of the Harp device. |
| Bottom LED | `TAG DETECTED` | Bottom | Blinks when a tag is detected. |
| Buzzer | `SP1` | Bottom | Sounds when a tag is detected. |

The two `TAG DETECTED` LEDs and the buzzer are the *hardware notifications* of the device. Each one can be configured or turned off, as described in [Buzzer and LEDs](notifications.md). The `TAG DETECTED` and `OUT0` LEDs stay off while the visual indicators of the device are disabled.

The board has no connector for a Harp clock synchronization signal.

## RFID module

The board accepts either of two pin-compatible modules. The module you mount decides which tags the reader detects.

| Module | Tags read | ID reported |
|-|-|-|
| ID-12LA | 125 kHz EM4001 or compatible | 40-bit number |
| ID-12LA-ISO | ISO 11785 FDX | 15-digit animal identification number |

[Detecting tags](tag-detection.md#tag-id-format) explains both ID formats.

| Module, top | Module, pins |
|:-:|:-:|
| ![Top of the ID-12LA module](../images/peripheral-front.jpg) | ![Pins of the ID-12LA module](../images/peripheral-back.jpg) |

To mount the module:

1. Unplug the USB cable.
2. Hold the module over the top side of the board with its pins facing the sockets. The two rows of pins have different lengths, matching the 5-position and 7-position sockets, so the module fits only one way.
3. Press the module down evenly until it sits flat on the sockets.

![Board with the ID-12LA module mounted](../images/device-back-with-mounted-peripheral-.jpg){width=400}

The antenna is inside the module, so present tags to the flat top of the module.

## Compatible tags

Tags come in several shapes. Buttons, glass capsules and cards all work, as long as the tag uses a format that the mounted module reads.

![A button tag, a glass capsule tag and a card tag](../images/accessory-compatible-tag-types.jpg){width=400}

How far away a tag can be read depends on the tag. Large tags such as cards are read from further away than small ones such as glass capsules. The module datasheets in the [Assets folder](https://github.com/harp-tech/device.rfidreader/tree/main/Assets) of the repository give the read range for reference tags.

## Digital output

The screw terminal carries one digital output, named `DO0` in the registers and `OUT0` on the board.

| Terminal | Signal |
|-|-|
| `+` | Output, 0 V when low and 5 V when high |
| `G` | Ground |

The output is a logic signal, meant for triggering or informing other equipment. It cannot power a load such as a valve or a motor. [Digital output](digital-output.md) describes how to control it.

## Dimensions

These dimensions are taken from the mechanical drawing of hardware version 1.2.

| | Dimension |
|-|-|
| Board outline | 45.0 × 26.5 mm |
| Board thickness | 1.6 mm |
| Mounting holes | 4 holes, 2.6 mm diameter |
| Mounting hole spacing | 32.0 × 21.0 mm |
| Height of the mounted RFID module above the top side | 11.2 mm |
| Height of the screw terminal below the bottom side | 10.0 mm |

The full drawing is in the [Hardware/Mechanical folder](https://github.com/harp-tech/device.rfidreader/tree/main/Hardware/Mechanical) of the repository, and the schematic, layout and bill of materials are in the [Hardware/PCB folder](https://github.com/harp-tech/device.rfidreader/tree/main/Hardware/PCB).
