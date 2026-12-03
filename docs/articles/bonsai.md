# Bonsai

Bonsai is a visual reactive programming language for building interactive experiments and processing data streams in real time. It supports a growing ecosystem of hardware and software packages that are commonly used in neuroscience. This article covers how to set up the RfidReader device in Bonsai.

> [!TIP]
> More information on Bonsai can be found in the official [documentation](https://bonsai-rx.org/docs/).

## First steps

We will use an introductory example to get started with the device in Bonsai. This example displays the ID of every tag that is detected by the RfidReader device. You will need a [tag](./peripherals/rfid-tags.md) that is compatible with the RFID module mounted on the device. We revisit this example in more detail in the "Examples" section.

Before beginning:
- Install [Bonsai](installation.md?tabs=bonsai#software-packages) and add the `Harp.RfidReader` and `Bonsai.StarterPack` packages.
- Mount the [RFID module](ports-connections.md?tabs=rfid-module#connections) on the device.
- Connect the [USB](ports-connections.md) cable to the computer.
- Launch "Bonsai" from the Windows Start menu.
- Hover over the workflow cell below, and click on the "Copy" icon on the top right.
- Paste the workflow into Bonsai.

:::workflow
![RfidReader first steps](../workflows/rfidreader-firststeps.bonsai)
:::

> [!TIP]
> If your workflow does not look like the one above, make sure that the [Harp.RfidReader and Bonsai.StarterPack](./installation.md#software-packages) packages are installed.

- Click on the [`RfidReader (Device)`] operator and set the `PortName` property to the communications port for the device (e.g. COM8).
- Click on the [`RfidReaderDataWriter (DeviceDataWriter)`] operator and set the `Path` property for the name and location of the save folder (e.g. `RfidReader.harp`).
- Press the "Start" button in Bonsai to run the workflow.
- Bring a tag close to the RFID module.

The buzzer sounds and the **TAG DETECTED** LEDs blink when the tag is detected. A [visualizer](xref:Bonsai.Design.VisualizerWindow) will automatically open when the workflow starts, displaying the ID of the tag and the time of the detection:

```text
210000537@10.351072
```

The device is ready to use! If, instead, an error appears in Bonsai, check out the [troubleshooting](errors.md) section.

Next, we suggest going through the "Examples" section if you are not familiar with using Harp devices in Bonsai.

Alternatively, if you have experience with Harp devices, you can check the [register table](xref:Harp.RfidReader) in the reference to access the device functionality directly.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`RfidReader (Device)`]: xref:Harp.RfidReader.Device
[`RfidReaderDataWriter (DeviceDataWriter)`]: xref:Harp.RfidReader.DeviceDataWriter
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
