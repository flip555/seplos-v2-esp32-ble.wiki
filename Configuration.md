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
| `read_settings_on_connect` | `false` | Read the `0x47` settings block ~3 s after connecting |
| `settings_interval` | `0s` | Re-read the settings block periodically; `0s` disables |
| `mac_slot` | `1` | NVS slot for a runtime-selected MAC; unique per hub |
| `auto_reboot` | `false` | Reboot when every hub has been silent for the timeout (guarded) |
| `auto_reboot_timeout` | `15min` | Silence window before the guarded reboot |
| `allow_writes` | `false` | Allow non-read `send` CIDs; does not gate the CAN protocol select |

The `auto_reboot` switch and `auto_reboot_timeout` number in Home Assistant are
NVS-backed and override these YAML values at boot, like the MAC.

Requests are serialised: the second request of a poll is sent 1.5 s after the
first. This avoids a module lockup seen when requests were written
back-to-back. A manual or automatic settings request also holds the link for
2.5 s so its reply cannot collide with a scheduled poll.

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

## Selects

```yaml
select:
  - platform: bms_bridge
    bms_bridge_id: hub1
    type: can_protocol
    name: "CAN protocol"
```

`can_protocol` reads the current value from the `0x51` device-info payload and
writes a change with `0x63`. Both commands use the same `1..6` code (Victron
`3`, SMA `4`). The selected value is published only after a `0x51` re-read
confirms it.

Protocol switching is not gated by `allow_writes`; that option still controls
raw `send` and other configuration writes.

## Selecting the MAC without reflashing

`ble_client` needs a MAC at compile time, but the component can override it at
runtime and persist the choice in NVS:

```yaml
text:
  - platform: bms_bridge
    bms_bridge_id: hub1
    type: mac
    mode: text
    name: "Pack MAC"
```

Enter `AA:BB:CC:DD:EE:FF` and the component stores it (slot `mac_slot`), points
the BLE client at it and reconnects. Enter `clear` (or `none`) to erase the
stored MAC. It survives reboots and OTA. Give every hub a unique `mac_slot` —
a duplicate is logged as an error, and the hubs would share the stored value. Use a
placeholder MAC in `ble_client` for the first flash; see
[Quick start](QuickStart).

When NVS is empty, the entity displays the `ble_client.mac_address` from YAML.
Entering a MAC stores it in NVS, which takes priority over YAML.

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
`send <hex>`. With `allow_writes: false` (the default) `send` only permits the
read CIDs `0x61`, `0x51`, `0x42`, `0x44` and `0x47`; anything else is refused.
`allow_writes: true` removes the filter.

## Settings

The `0x47` settings block is decoded read-only. Read it with the `settings`
button, automatically on connect (`read_settings_on_connect`), or periodically
(`settings_interval`); the `0xA1` parameter write path is not implemented. The
CAN protocol select (`0x63`) is the component's only write.

The block is validated before it is published: a stale cell-voltage block has
been observed parsed as settings (every threshold ~3.29 V, temperatures around
2000 °C). Such a block is rejected, the entities stay unavailable, and
`settings_raw` shows the payload for diagnosis.
