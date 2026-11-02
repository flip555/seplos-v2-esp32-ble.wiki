# Entities

All entities use `platform: bms_bridge`, `bms_bridge_id`, and an optional
`device_id` for sub-device grouping.

## Sensors

| `type` | Unit | Index |
|---|---|---|
| `total_voltage` | V | |
| `current` | A | |
| `power` | W | |
| `soc` | % | |
| `soh` | % | |
| `cycles` | | |
| `capacity` | Ah | |
| `remaining_capacity` | Ah | |
| `rated_capacity` | Ah | |
| `port_voltage` | V | |
| `cell_voltage` | V | required |
| `temperature` | °C | required (battery sensors only) |
| `ambient_temperature` | °C | |
| `power_temperature` | °C | |
| `cell_voltage_min` / `_max` / `_delta` | V | |
| `temperature_min` / `_max` | °C | |
| `full_charge` | Ah | |
| `full_charge_watts`, `remaining_watts`, `capacity_watts` | Wh | |
| `battery_watts` | W | |
| `cell_max_number`, `cell_min_number` | | |
| `temp_max_number`, `temp_min_number` | | |
| `temp_delta` | °C | |
| `balancing_cells` | | cells currently balancing |
| `invalid_cells` | | cells flagged invalid (vendor: cell invalidation) |
| `active_events` | | number of set event bits |
| `setting_*` | V / °C | |

## Settings types

`setting_cell_ov_alarm`, `setting_cell_ov_rec`, `setting_cell_uv_alarm`,
`setting_cell_uv_rec`, `setting_cell_ovp`, `setting_cell_ovp_rec`,
`setting_cell_uvp`, `setting_cell_uvp_rec`, `setting_balance_start`,
`setting_charge_forbid`, `setting_pack_ov_alarm`, `setting_pack_ov_rec`,
`setting_pack_uv_alarm`, `setting_pack_uv_rec`, `setting_pack_ovp`,
`setting_pack_ovp_rec`, `setting_pack_uvp`, `setting_pack_uvp_rec`,
`setting_charge_ovp`, `setting_charge_ovp_rec`, `setting_charge_temp_*`,
`setting_discharge_temp_*`, `setting_cell_heat`, `setting_cell_heat_rec`.

## Text sensors

| `type` | Contents |
|---|---|
| `profile` | active protocol name |
| `settings_raw` | settings block as hex |
| `scan_results` | deduplicated advertisements with RSSI |
| `output` | last console message / RX sample |
| `status_tail` | raw state-tail bytes after the status fields |
| `system_state` | Discharge / Charge / Float / Fully charged / Standby / Shutdown |
| `active_alarms` | names of the set event bits, comma separated |
| `crc_capture` | last rejected frame with length/CRC details |

## Binary sensors

| `type` | On when |
|---|---|
| `charge_switch` | charge switch closed |
| `discharge_switch` | discharge switch closed |
| `balancing` | at least one cell is balancing |
| `alarm` | at least one event bit is set |
| `cell_balancing` | that cell is balancing (requires `index`) |

## Switches

| `type` | On when |
|---|---|
| `auto_reboot` | guarded auto-reboot is enabled; the value is stored in NVS |

## Numbers

| `type` | Unit | Range |
|---|---|---|
| `auto_reboot_timeout` | min | 5–120 (silence window before the guarded reboot) |

Both are stored in NVS and override the YAML values at boot, so they can be
changed from Home Assistant without reflashing. `Pack MAC` also accepts
`clear` to erase the stored MAC.

`Pack MAC` shows the NVS value when one is stored; when NVS is empty it shows
the YAML `ble_client.mac_address`. Entering a MAC stores it in NVS and takes
priority over the YAML value.

## Selects

| `type` | Options | Source |
|---|---|---|
| `can_protocol` | Pylontech, Growatt, Victron, SMA, GINL, Studer | `0x51` byte 32, written with `0x63` |

```yaml
select:
  - platform: bms_bridge
    bms_bridge_id: hub1
    type: can_protocol
    name: "CAN protocol"
```

The select publishes the protocol reported in every `0x51` poll, so it follows
external changes and power cycles. Changing it sends one `0x63` frame with the
same `1..6` code (Victron `3`, SMA `4`), requests `0x51` again, and publishes
only the value the device confirms. Protocol switching is deliberately not
gated by `allow_writes`; that option still gates raw and other configuration
writes.

Do not use the Android APK's even-numbered enum (`2, 4, 6, 8, 10, 12`); this
firmware uses `1..6`, and the even values select the wrong protocol.
