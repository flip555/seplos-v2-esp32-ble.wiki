# Installation

## Requirements

- ESP32 with BLE (classic ESP32 or ESP32-S3)
- ESPHome 2026.5 or newer
- A Seplos / PACE V2 BMS advertising service `FF00`
  (characteristics `FF01` notify, `FF02` write)

## 1. Add the component

```yaml
external_components:
  - source: github://flip555/seplos-v2-esp32-ble@main
    components: [bms_bridge]
```

## 2. BLE tracker and client

```yaml
esp32_ble_tracker:
  scan_parameters:
    interval: 320ms
    window: 30ms
  on_ble_advertise:
    - lambda: |-
        id(hub1)->note_advert(x.address_str(), x.get_rssi(), x.get_name(),
                              (int) x.get_service_uuids().size());

ble_client:
  - mac_address: "AA:BB:CC:DD:EE:FF"
    id: pack1
```

The scan window is deliberately small: 30 ms out of 320 ms is enough for
discovery and leaves radio time for the connections.

## 3. The hub

```yaml
bms_bridge:
  id: hub1
  transport: ble
  ble_client_id: pack1
  profile: seplos_v2_ble
  address: 0x00
  update_interval: 10s
```

## 4. Entities

```yaml
esphome:
  devices:
    - id: pack1_live
      name: "Pack 1 Live"

sensor:
  - platform: bms_bridge
    bms_bridge_id: hub1
    device_id: pack1_live
    type: total_voltage
    name: "Pack voltage"
  - platform: bms_bridge
    bms_bridge_id: hub1
    device_id: pack1_live
    type: cell_voltage
    index: 1
    name: "Cell 1"
```

## 5. A second pack

```yaml
ble_client:
  - mac_address: "AA:BB:CC:DD:EE:01"
    id: pack1
  - mac_address: "AA:BB:CC:DD:EE:02"
    id: pack2

bms_bridge:
  - id: hub1
    ble_client_id: pack1
    profile: seplos_v2_ble
    update_interval: 10s
  - id: hub2
    ble_client_id: pack2
    profile: seplos_v2_ble
    update_interval: 11s
    poll_offset: 5s
```

`poll_offset` staggers the first poll so the two packs do not answer together.

## One central per pack

A pack accepts a single BLE connection. The vendor phone app holds a
background link, so close the app before the ESP32 connects to that pack.
