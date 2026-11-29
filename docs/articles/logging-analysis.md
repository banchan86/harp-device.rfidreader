# Logging and analysis

This article covers how data from the device is logged to disk, and how to read and plot the logged data using the [`harp-data`](installation.md#software-packages) Python package.

## Log data

Data from the device is logged by the [`GroupByRegister`] and [`MessageWriter`] operators in the Harp device pattern, which save raw data from all device registers in the Harp binary format, with one file for each register:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

The `FileName` property of the [`MessageWriter`] operator sets the folder and the base name of the files, and the address of each register is added to the name of its file. For instance, with `FileName` set to `RfidReader.harp\RfidReader.bin`, the [`InboundDetectionId`](detect-tags.md) register at address 32 is saved to `RfidReader.harp\RfidReader_32.bin`.

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `Enabled` to regularly log the device's Harp timestamp. The RFID Reader device only reports events when a tag is detected, so the heartbeat is useful to confirm that the device was running during periods without detections.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read and plot data from the [`InboundDetectionId`](detect-tags.md) register.

> [!NOTE]
> This example requires a Python environment with [harp-data](installation.md#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed. It also requires the `device.yml` file from the [RFID Reader](https://github.com/harp-tech/device.rfidreader) device repository, which describes the registers of the device.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Builds the device module from device.yml, returns a dataset reader
reader = data.open_dataset("RfidReader.harp", schema="device.yml")

# Lists every register in the reader by name and address
print(reader.contents)

# Load data from a particular register
df = reader.read("InboundDetectionId")  # by name
df = reader.read(32)                    # or by address

# Inspect DataFrame
print(df.head())

# Plot the ID of each detected tag against the device timestamp
df.plot(style="o")
plt.show()
```

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`GroupByRegister`]: xref:Bonsai.Harp.GroupByRegister
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`Device`]: xref:Harp.RfidReader.Device
