# Logging and analysis

This article covers how data from the device is logged to disk, and how to read and plot the logged data using the [`harp-data`](installation.md#software-packages) Python package.

## Log data

Data from the device is logged by the [`GroupByRegister`] and [`MessageWriter`] operators in the Harp device pattern, which save raw data from all device registers in the Harp binary format:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

The [`GroupByRegister`] operator splits the messages from the device by register, and the [`MessageWriter`] operator saves each group to a separate file. The files are named after the `FileName` property of the [`MessageWriter`] operator, followed by the address of the register. With the default `RfidReader.harp\RfidReader.bin`, the `RfidReader.harp` folder will contain files such as:

| File | Register |
| ---- | -------- |
| `RfidReader_32.bin` | [`InboundDetectionId`](detect-tags.md#visualize-inbound-detections) |
| `RfidReader_33.bin` | [`OutboundDetectionId`](detect-tags.md#visualize-outbound-detections) |
| `RfidReader_34.bin` | [`DO0State`](control-digital-output.md#visualize-output-events) |

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `Enabled` to regularly log the device's Harp timestamp. As the RFID Reader device only reports events when a tag is detected, the heartbeat is useful to confirm that the device was running during periods without detections.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

> [!NOTE]
> Existing files are not overwritten. If the files already exist, the workflow stops with an error unless the `Overwrite` property of the [`MessageWriter`] operator is enabled. Set a new folder in the `FileName` property for each recording.

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read and plot data from the [`InboundDetectionId`](detect-tags.md) register.

> [!NOTE]
> This example requires a Python environment with [harp-data](installation.md#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed. It also requires a copy of the [`device.yml`](https://github.com/harp-tech/device.rfidreader/blob/main/device.yml) file from the device repository in the `RfidReader.harp` folder, next to the logged files.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Finds device.yml in the folder, builds the device module, returns a dataset reader
reader = data.open_dataset("RfidReader.harp")

# Lists every register in the reader by name and address
print(reader.contents)

# Load data from a particular register
df = reader.read("InboundDetectionId")  # by name
df = reader.read(32)                    # or by address

# Inspect DataFrame
print(df.head())

# Plot the detections, each tag appears as a row of points at the value of its ID
df.plot(style=".")
plt.show()
```

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`GroupByRegister`]: xref:Bonsai.Harp.GroupByRegister
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`Device`]: xref:Harp.RfidReader.Device
