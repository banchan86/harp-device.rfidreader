# Logging and analysis

This article covers how data from the device is logged to disk, and how to read and plot the logged data using the [`harp-data`](installation.md?tabs=python#software-packages) Python package.

## Log data

Data from the device is logged by the [`GroupByRegister`] and [`MessageWriter`] operators in the Harp device pattern. The [`GroupByRegister`] operator separates the messages of each device register, and the [`MessageWriter`] operator saves the raw data from each register in the Harp binary format to its own file:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

The files are named after the `FileName` property of the [`MessageWriter`] operator, with the register address added to the name. With `FileName` set to `RfidReader.harp\RfidReader.bin`, the [`InboundDetectionId`](detect-tags.md) register at address 32 is saved to `RfidReader_32.bin` in the `RfidReader.harp` folder.

> [!NOTE]
> Select the generic `GroupByRegister (Harp)` operator from the `Bonsai.Harp` package for logging. The `GroupByRegister (Harp.RfidReader)` operator names the groups by register type instead of by address.

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `True` to regularly log the device's Harp timestamp.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read and plot data from the [`InboundDetectionId`](detect-tags.md) register.

> [!NOTE]
> This example requires a Python environment with [harp-data](installation.md?tabs=python#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed. It also requires the [`device.yml`](https://github.com/harp-tech/device.rfidreader/blob/main/device.yml) file of the RFID Reader, which describes the registers of the device. Download it from the device repository and place it next to the script.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Builds the device module from device.yml, returns a dataset reader
reader = data.open_dataset("RfidReader.harp", schema="device.yml")

# Lists every register in the reader by name and address
print(reader.contents)

# Load data from a particular register
df = reader.read("InboundDetectionId")   # by name
df = reader.read(32)                     # or by address

# Inspect DataFrame
print(df.head())

# Plot the ID of each detected tag against the time of detection
df.plot(style="o")
plt.show()
```

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
[`GroupByRegister`]: xref:Bonsai.Harp.GroupByRegister
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
