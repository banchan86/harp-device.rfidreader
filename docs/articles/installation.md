# Installation

This page covers the software you'll need to interact with the RFID Reader, as well as how to update the firmware on the device.

## Software packages

These steps are only required the first time you connect the device to a new computer, and you can install just the packages for the functionality you need.

# [Bonsai](#tab/bonsai)

[Bonsai](https://bonsai-rx.org/) is a visual reactive programming language that provides flexible and comprehensive control of the RFID Reader.

![Bonsai package manager](../images/installation-bonsaipackage.png){width=600}

- Download and install [Bonsai](https://bonsai-rx.org/docs/articles/installation.html).
- Launch Bonsai and install the `Harp.RfidReader` package by searching for it in the [Bonsai package manager](https://bonsai-rx.org/docs/articles/packages.html). Tick the "Show advanced" checkbox if it does not appear.
- Install the `Bonsai.StarterPack` package to follow along with the examples in this user guide.

# [Python](#tab/python)

The [Harp](https://harp-tech.org/python/) library provides a Python interface for controlling Harp devices and [loading](logging-analysis.md) recorded data. To install the full library, install it in a Python environment with:

```cmd
pip install harp
```

To install the interface for the <Device>:

```cmd
pip install harp-rfidreader
```

To install only the package necessary for loading data:

```cmd
pip install harp-data
```

> [!NOTE]
> Substitute `uv add` for `pip install` if you are using the [uv](https://docs.astral.sh/uv/) package manager.

***

## Firmware update

New features are added and bugs are fixed with firmware updates which are published on the [release page](https://github.com/harp-tech/device.rfidreader/releases) in the device GitHub repository. Each release contains a `.hex` file tagged with the firmware (`fw`) and hardware (`hw`) version. For instance, `RfidReader-fw1.4-harp1.15-hw1.3-ass0.hex` is firmware v1.4 for a hardware v1.3 RFID Reader. Download the latest firmware version that matches the [hardware version](device.md#hardware) of the board from the "Assets" section under each release.

> [!TIP]
> The hardware version is printed on the PCB silkscreen (e.g. `harp RFID reader v1.3`).

The firmware can be updated with Harp Regulator, or from a terminal with the Harp Toolkit.

# [Regulator](#tab/regulator)

[Harp Regulator](https://harp-tech.org/regulator/) is a desktop app that identifies the Harp device on a serial port and writes firmware to it, either a newer release that it finds for the device or the downloaded `.hex` file.

![Regulator window showing firmware update](../images/installation-regulator-firmware.png){width=600}

1. Download and install [Harp Regulator](https://harp-tech.org/regulator/#installation).
2. Connect the device to the computer and launch Harp Regulator.
3. Select the serial port of the device in the "Ports" list. Click the refresh button next to "Ports" if the device was connected after Harp Regulator was launched.
4. Open the "Firmware" tab, which shows the firmware version on the device.
5. If Harp Regulator offers a newer firmware release, click "Write firmware". Otherwise, click "Load firmware from file...", select the downloaded `.hex` file, then click "Write firmware".
6. Keep the device connected until the update completes, then click "Done".

After the update, the device will reboot with the new firmware.

# [Toolkit](#tab/toolkit)

The [Harp Toolkit](https://harp-tech.org/toolkit/) is a command-line tool for working with Harp devices. It is distributed as a [.NET tool](https://learn.microsoft.com/dotnet/core/tools/global-tools).

- Download and install the [.NET SDK](https://dotnet.microsoft.com/download), version 8 or later.
- Install the toolkit from a terminal with:

```cmd
dotnet tool install -g Harp.Toolkit
```

- Update the firmware with the serial port of the device and the downloaded `.hex` file:

```cmd
harp.toolkit update --port COM3 RfidReader-fw1.4-harp1.15-hw1.3-ass0.hex
```

The toolkit checks that the file matches the device before writing it, and waits for the device to restart with the new firmware. Run `harp.toolkit list` to find the serial port of the device. The toolkit [firmware update](https://harp-tech.org/toolkit/articles/update.html) documentation describes every option.

***

[!INCLUDE [](../includes/version-footer.md)]
