# Getting started

This page takes you from an unboxed device to a tag ID on screen in Bonsai.

## What you need

- A Harp RFID Reader board and its reader module.
- A USB cable that fits the connector on your board. Hardware v1.3 has a USB-C connector.
- At least one [compatible tag](tags.md).
- A Windows computer with [Bonsai](https://bonsai-rx.org/docs/articles/installation.html) installed.

## Assemble and connect the device

1. Push the reader module into the two rows of sockets on the back of the board. The module has five pins on one edge and six on the other, so it fits only one way round. See [Hardware overview](hardware.md#reader-module) for a photo.
2. Connect the board to the computer with the USB cable. The board is powered from USB and needs no other supply.
3. Wait for the computer to list a new serial (COM) port and note its name, for example `COM3`.

## Install the Bonsai package

1. Open Bonsai and select **Manage Packages**.
2. Search for `Harp.RfidReader` and install it. The `Bonsai.Harp` package it depends on is installed with it.

The [Bonsai package manager guide](https://bonsai-rx.org/docs/articles/packages.html) describes these steps in detail.

## Read your first tag

Build the workflow below, or copy it with the button in its top-right corner and paste it into the Bonsai editor.

:::workflow
![Workflow that reads the ID of each detected tag](../workflows/getting-started.bonsai)
:::

1. Select the `RfidReader` node and set its `PortName` property to the port you noted earlier.
2. Start the workflow.
3. Double-click the `InboundDetectionId` node to open its visualizer.
4. Hold a tag close to the reader module.

With the default settings the device beeps and both `TAG DETECTED` LEDs blink for half a second. The visualizer shows the tag ID as a number. [Compatible tags](tags.md#how-tag-ids-are-reported) explains how that number relates to the ID printed on a tag.

The workflow has two nodes:

- `RfidReader` is the device node. It opens the serial port, puts the device in active mode and emits every message the device sends.
- [`Parse`](xref:Harp.RfidReader.Parse) picks the messages of one register and converts them into values. Here its `Register` property is set to [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId), the register that reports a tag entering the antenna field.

## If nothing happens

| Symptom | Check |
|-|-|
| The workflow stops with an error when it starts | `PortName` is the port of this device, and no other program has the port open. |
| The device does not react to a tag | The reader module is fully seated. Bring the tag closer and try turning it, because the read range depends on tag size and orientation. |
| The device beeps but Bonsai shows nothing | The `Parse` node is connected to the `RfidReader` node and its `Register` is `InboundDetectionId`. |
| Bonsai shows IDs but the device stays silent and dark | The notifications are disabled. See [Notifications](notifications.md). |
| Only some tags are reported | Tag matching is active. See [Tag matching](tag-matching.md). |

## Next steps

- [Detecting tags](tag-detection.md) adds timestamps and reports when a tag leaves.
- [Notifications](notifications.md) changes or silences the buzzer and LEDs.
- [Digital output](digital-output.md) pulses the screw terminal output when a tag is detected.
