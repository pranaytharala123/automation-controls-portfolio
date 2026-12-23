# Embedded bench test record - sample

| Test | Method | Expected | Result |
|---|---|---|---|
| Sensor input | Apply known signal | Reading within tolerance | Pass |
| CAN timeout | Stop CAN messages | Fault code set, safe output | Pass |
| Modbus retry | Disconnect slave briefly | Retry then recover | Pass |
| Watchdog | Hold task in test build | Controller resets to safe state | Pass |

Generic bench-test format. No client firmware or hardware data.
