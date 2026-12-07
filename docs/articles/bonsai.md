# Bonsai

Bonsai is a visual reactive programming language for building interactive experiments and processing data streams in real time. It supports a growing ecosystem of hardware and software packages that are commonly used in neuroscience. This article covers how to set up the RFID Reader device in Bonsai.

> [!TIP]
> More information on Bonsai can be found in the official [documentation](https://bonsai-rx.org/docs/).

## First steps

We will use an introductory example to get started with the device in Bonsai. This example displays the ID of every tag that is presented to the RFID Reader device. You will need the [reader module](ports-connections.md?tabs=reader-module#connections) mounted on the device and one compatible [tag](./peripherals/tags.md). We revisit this example in more detail in the "Examples" section.

Before beginning:
- Install [Bonsai](installation.md?tabs=bonsai#software-packages) and add the `Harp.RfidReader` and `Bonsai.StarterPack` packages.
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
- Click on the [`MessageWriter`] operator and set the `FileName` property for the name and location of the saved data (e.g. `RfidReader.harp\RfidReader.bin`).
- Press the "Start" button in Bonsai to run the workflow.

A [visualizer](xref:Bonsai.Design.VisualizerWindow) will automatically open when the workflow starts. Hold a tag close to the reader module. The buzzer sounds, the **TAG DETECTED** LEDs blink and the visualizer displays the ID of the tag, followed by the timestamp of the detection in seconds:

```text
210000537@12.001504
```

The device is ready to use! If, instead, an error appears in Bonsai, check out the [troubleshooting](errors.md) section.

Next, we suggest going through the "Examples" section if you are not familiar with using Harp devices in Bonsai.

Alternatively, if you have experience with Harp devices, you can check the [register table](xref:Harp.RfidReader.Device) in the reference to access the device functionality directly.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`RfidReader (Device)`]: xref:Harp.RfidReader.Device
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`InboundDetectionId`]: xref:Harp.RfidReader.InboundDetectionId
