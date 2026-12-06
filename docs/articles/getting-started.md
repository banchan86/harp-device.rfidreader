# Getting started

This page takes you from an unconnected board to reading the ID of a tag in [Bonsai](https://bonsai-rx.org/).

## What you need

- The Harp RFID Reader with an RFID module mounted. See [Hardware](hardware.md#rfid-module) for how to mount it.
- A USB cable that fits the board, and a computer running Windows.
- A tag that the mounted module can read. See [Compatible tags](hardware.md#compatible-tags).

## Connect the device

1. Connect the board to the computer with the USB cable.
2. Find the name of the serial port that the computer assigned to the board, such as `COM3`. On Windows, the port is listed in Device Manager under **Ports (COM & LPT)**.

## Install the Bonsai package

1. [Install Bonsai](https://bonsai-rx.org/docs/articles/installation.html) if you have not already.
2. Open the [package manager](https://bonsai-rx.org/docs/articles/packages.html) and install the `Harp.RfidReader` package.

## Read a tag

The workflow below connects to the device and extracts the ID of every tag that it detects.

:::workflow
![Read the ID of detected tags](../workflows/read-tag-id.bonsai)
:::

1. Copy the workflow into Bonsai, or build it yourself: add an `RfidReader` source, then a [`Parse`](xref:Harp.RfidReader.Parse) operator, and set the `Register` property of `Parse` to [`InboundDetectionId`](xref:Harp.RfidReader.InboundDetectionId).
2. Select the `RfidReader` node and set its `PortName` property to the serial port of the board.
3. Start the workflow and double-click the `InboundDetectionId` node to open its visualizer.
4. Hold a tag close to the top of the RFID module.

The buzzer sounds, both `TAG DETECTED` LEDs blink, and the visualizer shows the ID of the tag as a number.

> [!NOTE]
> The visualizer shows `0` as soon as the workflow starts. The `RfidReader` operator asks the device for the current value of every register when it connects, and an ID of `0` means that no tag is in range. [Detecting tags](tag-detection.md#example) shows how to keep only the detection events.

## Next steps

- [Detecting tags](tag-detection.md) explains the detection events, their timestamps and the format of the IDs.
- [Matching tag IDs](tag-matching.md) shows how to report only the tags you choose.
- [Digital output](digital-output.md) shows how to signal a detection to other equipment.
- [Buzzer and LEDs](notifications.md) shows how to change or silence the notifications.
