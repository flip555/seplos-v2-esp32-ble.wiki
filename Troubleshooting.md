# Troubleshooting

## A pack shows no data

1. Close the vendor phone app — it holds a BLE connection.
2. Check the MAC address and that the pack advertises `FF00`.
3. Look at `scan_results` for RSSI; below roughly −80 dBm connections become
   unreliable.

## Reading the counters

Each hub logs a line every 30 seconds:

```
hub seplos_v2_ble: chunks=41 bytes=1093 frames=6 buf=0 crc=0 drops=0 valid=1
```

- `frames` should keep climbing
- `crc` and `drops` should stay near zero
- `buf` should return to 0

A rising `crc` with no `frames` means frames arrive but fail validation.
A static `chunks` count means nothing is arriving at all.

## Pack freezes, then recovers briefly

Some modules stop notifying after a short exchange. The component cycles the
BLE link after 60 seconds without bytes. If it still stalls:

- check `crc_capture`
- try a lower `update_interval`
- move the ESP32 closer

## Two packs

Packs must not answer simultaneously. Use different `update_interval` values
and a `poll_offset` on the second hub.

## Nothing decodes at all

Compare the pack's firmware versions. Frames captured from one firmware
version did not validate on another; both packs on the same version decode
with the same parser.

## A pack is offline but the ESP is fine

BLE links can drop and not come back on their own. The component cycles the
link after 60 s without frames; if the pack still shows `nan`:

- press **Restart ESP** (the examples include `button: platform: restart`)
- **Safe mode** boots without the BLE stack if a link keeps wedging
- check `BLE scan results` to confirm the pack is still advertising; if it is
  missing, it may be connected to the vendor phone app
