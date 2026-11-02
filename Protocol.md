# Protocol

## Frame

```
7E  <ver>  <addr>  <CID2>  <lchksum>  <len_hi>  <len_lo>  <INFO>  <CRC16>  0D
```

- `CID2` is at offset **3**
- `len_hi/len_lo` at offsets 5-6 = INFO length
- total = 10 + len
- CRC16-XMODEM over bytes 1 … (total − 4)

## Command IDs

| CID2 | Contents |
|---|---|
| `0x61` | live status |
| `0x51` | device info |
| `0x47` | settings block |
| `0x63` | CAN protocol switch (one byte, same `1..6` code as `0x51`) |
| `0x44` | alarm request — no response observed over BLE (the 0x61 frame already carries the event bits) |
| `0xA2` / `0xA3` | unsolicited state change |
| `0x81` | error |

## Status payload (0x61)

1. cell voltages (16-bit, millivolts)
2. temperature count byte, then temperatures (tenths of Kelvin)
3. current (signed, 0.01 A)
4. pack voltage (0.01 V)
5. remaining capacity (0.01 Ah)
6. custom counter
7. capacity (0.01 Ah)
8. SOC (0.1 %)
9. rated capacity (0.01 Ah)
10. cycles
11. SOH (0.1 %)
12. port voltage (0.01 V)
13. the state tail (39 bytes for 16 cells / 6 temp words)

### State tail

With `c` cells and `t` temperature words (16S profile: `c=16`, `t=6`), the tail
after port voltage is:

| Offset | Size | Field |
|---|---|---|
| +0 | `c` | battery warning byte, one per cell |
| +c | `t-2` | temperature warning byte, one per battery temp |
| +c+t-2 | 1 | ambient temperature warning |
| +c+t-1 | 1 | power temperature warning |
| +c+t | 1 | charge current warning |
| +c+t+1 | 1 | reserved |
| +c+t+2 | 1 | system state bitmask |
| +c+t+3 | 1 | switch state (bit0 charge switch closed, bit1 discharge closed) |
| +c+t+4 | 1 | `n`, number of event bytes |
| +c+t+5 | `n` | event bits, 8 per byte, LSB first (vendor alarm order) |
| … | ceil(c/8) | per-cell balance bits |
| … | ceil(c/8) | per-cell invalidation bits (vendor "cell invalidation") |

System state values are single bits: `0x01` discharge, `0x02` charge, `0x04`
float, `0x08` fully charged, `0x10` standby, `0x20` shutdown.

A healthy discharging pack reads `00 x24  01 03 08  00 x12`: discharge, both
switches closed, eight event bytes (all zero), two balance bytes and two
invalidation bytes.

The temperature block is not all cell sensors: the first `t-2` are battery
temperatures and the last two are **ambient** and **power/MOSFET**.

The event bits follow the vendor alarm table (64 bits): sensor invalidation
byte first, then cell/pack OV/UV, charge/discharge temperature warn+protect,
ambient/power temperature, heating, overcurrent, short circuit, remaining
capacity, EEP/RTC faults and so on. `active_alarms` lists the set ones by name.

## Settings block (0x47)

Two header bytes, then big-endian 16-bit words. See the repository
`docs/protocol.md` for the full word table.

## CAN protocol switch (0x63)

The active inverter protocol is reported in the `0x51` payload, not in `0x47`:

| Payload byte | Meaning |
|---|---|
| 32 | CAN protocol (`1..6`) |
| 33 | RS485 protocol (`1..6`) |

`0x63` writes the CAN protocol with one payload byte, using the same value that
`0x51` reports:

| Protocol | `0x51` value / `0x63` payload |
|---|---|
| Pylontech | 1 |
| Growatt | 2 |
| Victron | 3 |
| SMA | 4 |
| GINL | 5 |
| Studer | 6 |

The Android APK's `PROTOCOL_CAN` enum maps the same list to `2, 4, 6, 8, 10,
12`; that is wrong for this firmware. Sending `6` selects Studer, not Victron.

This is the only write implemented by the component. `0xA1` parameter writes
remain unimplemented.
