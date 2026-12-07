# Logging and analysis

This article covers how data from the device is logged to disk, and how to read the logged data using the [`harp-data`](installation.md#software-packages) Python package.

## Log data

Data from the device is logged by the [`MessageWriter`] operator in the Harp device pattern, which saves every message from the device in the Harp binary format to the file set in its `FileName` property:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `Enabled` to log the device's Harp timestamp every second. The RfidReader device only sends messages when a tag is detected or a command is executed, so the heartbeat is a useful record that the device was running during long periods without detections.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

> [!NOTE]
> The [`MessageWriter`] operator does not replace an existing file by default. To run the workflow again, change the `FileName` property, set the `Suffix` property to `Timestamp` to give every run its own file, or set the `Overwrite` property to `True`.

## Log one file per register

The file saved by the device pattern holds the messages of every register in the order they arrived. For analysis, it is easier to work with one file per register, which is the layout the `harp-data` package reads. To log in this layout, replace the [`MessageWriter`] operator in the device pattern with a separate branch that groups the messages by register before saving them:

:::workflow
![Log one file per register](../workflows/logginganalysis-perregister.bonsai)
:::

- Connect the [`Device`] operator directly to the [`PublishSubject`] operator named `RfidReader Events`.
- Insert a [`GroupByRegister`] operator from the `Bonsai.Harp` package and connect the [`Device`] operator to it, as a second branch.
- Insert a [`MessageWriter`] operator after [`GroupByRegister`] and set the `FileName` property to the folder and base name of the files (e.g. `RfidReader.harp/RfidReader.bin`).

Run the workflow. The folder is created automatically, and each register is saved to its own file named after the register address (e.g. `RfidReader.harp/RfidReader_32.bin` for the tag arrivals). The address of every register is listed in the [register table](xref:Harp.RfidReader.Device).

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read the tag arrivals from the [`InboundDetectionId`](detect-tags.md) register and plot the number of detections of each tag.

> [!NOTE]
> This example requires data logged with [one file per register](#log-one-file-per-register), and a Python environment with [harp-data](installation.md#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Read the file of the InboundDetectionId register (address 32)
df = data.read("RfidReader.harp/RfidReader_32.bin", keep_type=True)

# Keep the detections and leave out the value read by the register dump
arrivals = df[df["message_type"] == "Event"]

# Inspect DataFrame, indexed by the Harp timestamp of each detection
print(arrivals.head())

# Plot the number of detections of each tag
arrivals["value"].astype(str).value_counts().plot.bar()
plt.show()
```

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`GroupByRegister`]: xref:Bonsai.Harp.GroupByRegister
[`PublishSubject`]: xref:Bonsai.Reactive.PublishSubject
[`Device`]: xref:Harp.RfidReader.Device
