# Logging and analysis

This article covers how data from the device is logged to disk, and how to read and plot the logged data using the [`harp-data`](installation.md?tabs=python#software-packages) Python package.

## Log data

Data from the device is logged by the [`MessageWriter`] operator in the Harp device pattern, which saves every message from the device in the Harp binary format to the file set in its `FileName` property:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `True` to regularly log the device's Harp timestamp.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

> [!TIP]
> The [`MessageWriter`] operator does not replace a log file that already exists. To keep the data from every run, set its `Suffix` property (e.g. `Timestamp`), or enable `Overwrite` to replace the previous file.

## Log a single register

The log file of the Harp device pattern holds the messages of every register. To analyze one register, save its messages to a file of their own. The workflow below logs the [`InboundDetectionId`](detect-tags.md) events:

:::workflow
![Log a single register](../workflows/logginganalysis-register.bonsai)
:::

- Insert a [`SubscribeSubject`] operator named `RfidReader Events`.
- Insert a [`FilterRegister`] operator and set the `Register` property to `InboundDetectionId`.
- Insert a [`MessageWriter`] operator and configure the following properties:
    - `FileName` - Set the name and location of the file (e.g. `RfidReader_32.bin`, where 32 is the address of the register).
    - `MessageType` - Select `Event` to leave out the value recorded by the register dump.

Run the workflow and present a tag to the reader. Every detection is added to the file.

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read and plot data from the [`InboundDetectionId`](detect-tags.md) register.

> [!NOTE]
> This example requires a Python environment with [harp-data](installation.md?tabs=python#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Read the log file of a single register, inferring the layout of its payload
df = data.read("RfidReader_32.bin")

# Inspect DataFrame
print(df.head())

# Plot the ID of every detected tag against the time it was detected
df.plot(style="o")
plt.show()
```

> [!WARNING]
> **TODO**: Run this Python example against a file logged from the device. It was written from the `harp-data` documentation and has not been executed.

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`Device`]: xref:Harp.RfidReader.Device
[`FilterRegister`]: xref:Harp.RfidReader.FilterRegister
[`MessageWriter`]: xref:Bonsai.Harp.MessageWriter
[`SubscribeSubject`]: xref:Bonsai.Expressions.SubscribeSubject
