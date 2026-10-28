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
| `0x44` | alarm request — no response observed over BLE |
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
13. 39 bytes of unmapped state data

## Settings block (0x47)

Two header bytes, then big-endian 16-bit words. See the repository
`docs/protocol.md` for the full word table.

Writes are not implemented.
