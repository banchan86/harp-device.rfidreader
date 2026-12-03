> [!WARNING]
> Setting any of the match ID registers to a value other than `0` filters every tag detection on the RfidReader device. Tags that are not in the match list are ignored: they do not generate detection events, notifications or output pulses. Set all four registers back to `0` to detect every tag again.
