> Copied from the cabin instance's `/config/esphome/README_water_heater.md` on 2026-12-14. The cabin may have changed since.

# Water Heater Controller

## Overview

Simple ESPHome GPIO relay control for the hot water tank heater (same pattern as the water pump). The **Power** switch *is* the relay: what Home Assistant shows is what is energized. After power loss, Power restores to the **last known state** (`RESTORE_DEFAULT_OFF`).

Pump gating, water-system modes, and "heater off when pump off" live in **Home Assistant**, not on the ESP.

## Entities

| Control / sensor | Meaning |
| ---------------- | ------- |
| **Power** (`switch.waterheater_power`) | Heater relay ON/OFF |
| **Diagnostics** | WiFi signal, uptime, IP, etc. from `common.yaml` |

## Hardware

- **ESP8266**: ESP-01 with 1MB flash
- **Relay**: Single channel on GPIO15
- **Push button**: GPIO13 toggles Power
- **Blue LED**: GPIO02 (inverted) — solid = WiFi connected, blink = disconnected

## Pin Configuration

| GPIO | Function |
| ---- | -------- |
| GPIO13 | Physical button (toggle Power) |
| GPIO15 | Heater relay |
| GPIO02 | Blue WiFi status LED (inverted) |

## Behavior

- **Remote / HA**: Toggle `switch.waterheater_power`
- **Local button**: Toggles the same Power/relay
- **Power restore**: Last state from flash after reboot/outage
- **HA safety** (not on ESP): e.g. block heater when pump is OFF, mode scripts in `packages/water_system_modernized.yaml` / `automations.yaml`

## Seasonal / dry-fire note

Software does not sense tank level. Use Water System Mode (**Winter** / **Shutdown/Maintenance**) while priming; switch to **Normal** only when the tank is full and the system is ready.

## Installation

1. Ensure `secrets.yaml` has WiFi, API, OTA, and AP credentials
2. `esphome compile water-heater.yaml`
3. `esphome upload water-heater.yaml`
4. Device auto-discovers in Home Assistant via ESPHome

## Troubleshooting

1. **No heat but Power ON in HA** — Check breaker, wiring, and that the physical relay is closing. Power now tracks the relay directly.
2. **Heater ON with pump OFF** — HA safety automations should turn heater off; verify those automations are enabled.
3. **Device not responding** — Check WiFi / `secrets.yaml` / LED blink pattern.

## Configuration Files

- `water-heater.yaml` — device config
- `packages/common.yaml` — shared WiFi/API/diagnostics
- `secrets.yaml` — credentials
