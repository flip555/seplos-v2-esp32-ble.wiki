# Configuration

## `bms_bridge`

| Key | Default | Description |
|---|---|---|
| `id` | required | Hub id |
| `transport` | `ble` | Transport (BLE only today) |
| `profile` | required | `seplos_v2_ble` |
| `ble_client_id` | | The `ble_client` to use |
| `address` | `0x00` | BMS address byte |
| `update_interval` | `10s` | Poll interval |
| `poll_offset` | `0s` | Delay before the first poll (stagger packs) |

Requests are serialised: the second request of a poll is sent 1.5 s after the
first. This avoids a module lockup seen when requests were written
back-to-back.

## Sensors

```yaml
sensor:
  - platform: bms_bridge
    bms_bridge_id: hub1
    device_id: pack1_live   # optional, groups entities
    type: total_voltage
    name: "Pack voltage"
    index: 1                # only for cell_voltage / temperature
```

## Text sensors

```yaml
text_sensor:
  - platform: bms_bridge
    bms_bridge_id: hub1
    device_id: pack1_diag
    type: crc_capture
    name: "CRC capture"
```

Types: `profile`, `settings_raw`, `scan_results`, `output`, `status_tail`,
`crc_capture`.

## Buttons and console

```yaml
button:
  - platform: bms_bridge
    bms_bridge_id: hub1
    type: scan
    name: "Scan"
  - platform: bms_bridge
    bms_bridge_id: hub1
    type: settings
    name: "Read settings"
```

Types: `scan`, `run`, `settings`, `alarms`.

The console text entity accepts `connect`, `disconnect`, `pair`, `dump` and
`send <hex>`.

## Settings

The `0x47` settings block is decoded read-only. Read it with the `settings`
button; there is no write path in the component.
