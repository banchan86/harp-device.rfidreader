---
uid: Harp.RfidReader.Device
title: Registers
---

# RfidReader device

<div class="text-secondary d-flex flex-wrap column-gap-4">
  <dl><div><dt>WhoAmI</dt><dd>2094</dd></div></dl>
  <dl><div><dt>Log files</dt><dd><code>RfidReader_&lt;address&gt;.bin</code></dd></div></dl>
</div>

Use the [Harp device pattern](https://harp-tech.org/articles/operators.html#device-pattern) to initialize the device, log data, and send commands to and receive messages from the RfidReader device.

:::workflow
![Harp device pattern](../workflows/harp-devicepattern.bonsai)
:::

Check out the following in-depth guides to learn how to access the device functionality with the `Harp.RfidReader` package:

- [Detect tags](../articles/detect-tags.md)
- [Match tags](../articles/match-tags.md)
- [Control digital output](../articles/control-digital-output.md)
- [Configure notifications](../articles/configure-notifications.md)
- [Logging and analysis](../articles/logging-analysis.md)

## Registers

The core registers implemented by every Harp device, such as `WhoAmI` and `OperationControl`, are described in the [Device Registers and Operation specification](https://harp-tech.org/protocol/Device.html).

[!INCLUDE [](../../artifacts/docs/registers/registers.md)]
