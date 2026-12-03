# Logging and analysis

This article covers how data from the device is logged to disk, and how to read and plot the logged data using the [`harp-data`](installation.md#software-packages) Python package.

## Log data

Data from the device is logged by the [`DeviceDataWriter`] operator in the Harp device pattern, which saves raw data from all device registers in the Harp binary format to the folder set in its `Path` property:

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

While the workflow is running, data is logged as the device executes commands and reports events. Two properties of the [`Device`] operator are also important for logging:

- `DumpRegisters` - Enabled by default, the register dump records the value of every register when the device initializes, along with the Harp timestamp for when the value was read. This is useful for capturing the initial state of the device at the start of the experiment.
- `Heartbeat` - Disabled by default, set this property to `Enabled` to regularly log the device's Harp timestamp. The RfidReader device only reports events when a tag is detected or the output is pulsed, so the heartbeat is useful to confirm that the device stayed connected during periods without detections.

> [!WARNING]
> The Harp timestamps from the register dump can be used as an approximate start time for the workflow or experiment, but keep in mind that other devices in the workflow may initialize at a different time.

> [!WARNING]
> The RfidReader device has no synchronization clock input, so its timestamps are not on the same clock as other Harp devices. See the [event alignment](ports-connections.md?tabs=event-alignment#connections) connection to align tag detections with data from other devices.

## Analyze data

The [`harp-data`](https://harp-tech.org/python/) package imports data stored in the Harp binary format as [pandas](https://pandas.pydata.org/) DataFrames, which can then be analyzed with any `pandas` compatible plotting or analysis library.

The following example demonstrates how to read the [`InboundDetectionId`](detect-tags.md) and [`OutboundDetectionId`](detect-tags.md#visualize-outbound-detections) registers, and plot the times at which each tag was detected.

> [!NOTE]
> This example requires a Python environment with [harp-data](installation.md#software-packages) and [`matplotlib`](https://matplotlib.org/) (used by `pandas` as a plotting backend) installed.

```python
# Import the dependencies
import matplotlib.pyplot as plt
from harp import data

# Finds device.yml in the folder, builds the device module, returns a dataset reader
reader = data.open_dataset("RfidReader.harp")

# Lists every register in the reader by name and address
print(reader.contents)

# Load data from a particular register
inbound = reader.read("InboundDetectionId")  # by name
inbound = reader.read(32)                    # or by address
outbound = reader.read("OutboundDetectionId")

# Inspect DataFrame
print(inbound.head())

# The first column of the DataFrame holds the tag ID
tags = inbound.iloc[:, 0]

# Count the detections of each tag
print(tags.value_counts())

# Plot the time of every detection, with one row per tag
plt.scatter(inbound.index, tags.astype(str), marker="|")
plt.xlabel("Time (s)")
plt.ylabel("Tag ID")
plt.show()
```

[!INCLUDE [](../includes/version-footer.md)]

<!--Reference Style Links -->
[`DeviceDataWriter`]: xref:Harp.RfidReader.DeviceDataWriter
[`Device`]: xref:Harp.RfidReader.Device
