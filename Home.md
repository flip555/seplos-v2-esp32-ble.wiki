# Seplos V2 BLE bridge for ESPHome

A read-only-by-default ESPHome component that reads Seplos / PACE V2 battery BMS units
over Bluetooth LE on an ESP32 and exposes typed entities to Home Assistant.

## Pages

- **[Quick start](QuickStart)** — one flash, then pick the pack MAC from Home Assistant
- **[Installation](Installation)** — requirements, first configuration, adding packs
- **[Configuration](Configuration)** — every option and entity field
- **[Entities](Entities)** — sensor, text sensor and button types
- **[Protocol](Protocol)** — frame layout and field offsets
- **[Troubleshooting](Troubleshooting)** — counters, stalls, range, common mistakes

## Features

- Pack voltage, current, power, SOC, SOH, cycles, capacity, port voltage
- Every cell voltage and temperature probe, min/max/delta and derived energy
- Device identity and the settings block, decoded read-only
- Optional read-verified CAN protocol select (Pylontech / Growatt / Victron / SMA / GINL / Studer)
- Multiple packs on one ESP32, grouped as sub-devices
- Diagnostics: per-hub counters and CRC-failure capture
- Stall recovery for modules that stop notifying

Configuration writes are deliberately not implemented, except the CAN protocol
select. See the [issue tracker](https://github.com/flip555/seplos-v2-esp32-ble/issues).
