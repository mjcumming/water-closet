> Copied from the cabin instance's `/config/esphome/README_water_flush_valve.md` on 2026-12-14. The cabin may have changed since.

# UV Water Cooling Flush Valve Controller

ESPHome configuration for automated UV sterilizer cooling flushes on a SONOFF Basic R2.

## Device Information

- **Device**: SONOFF Basic R2 10A
- **Microcontroller**: ESP8266 (1MB Flash)
- **Configuration File**: `water-flush-valve.yaml`
- **Purpose**: Prevent UV sterilizer overheating through periodic circulation

## Features

- **On-device scheduling**: Flushes on a configurable interval when UV Cooling is enabled
- **Manual flush**: Physical button or Home Assistant button
- **No direct valve switch in HA**: Relay is internal; flushes are always timed
- **Boot state**: Relay always OFF after power-up
- **Bi-color LED**: Red follows relay; blue shows WiFi status

## Hardware (SONOFF Basic R2)

| Pin | Function |
|-----|----------|
| GPIO12 | Relay (red LED follows relay in hardware) |
| GPIO13 | Blue LED (software, active-low) |
| GPIO0 | Manual flush button |

Red is **not** controlled from GPIO1. When the relay is on, the LED is red.

## LED Indicator

| State | Appearance |
|-------|------------|
| Flushing | Solid red (relay on, blue off) |
| WiFi connected, idle | Solid blue |
| WiFi disconnected, idle | Flashing blue |

## Home Assistant Entities

| Entity | Purpose |
|--------|---------|
| `switch.uv_water_flush_valve_uv_cooling_enabled` | Enable/disable auto-flush |
| `number.uv_water_flush_valve_flush_interval` | Minutes between auto-flushes (30–180, default 120) |
| `number.uv_water_flush_valve_flush_duration` | Seconds per flush (1-300, default 3) |
| `button.uv_water_flush_valve_manual_flush_now` | Run one flush now |

Diagnostics from `common.yaml`: WiFi signal, uptime, IP, restart button.

## Operation

1. Turn on **UV Cooling Enabled** for automatic flushes.
2. Set **Flush Interval** and **Flush Duration** as needed.
3. Use **Manual Flush Now** or the physical button for an immediate flush.
4. Water-system mode automations can still enable/disable UV Cooling; they do not drive the relay directly.

## Installation

```bash
esphome run water-flush-valve.yaml
```

Uses `secrets.yaml` via `common.yaml` for WiFi and API keys. OTA target IP: `192.168.6.94` (see `device_ip` substitution).

## Flash / Persistence

Nothing critical is stored in flash for flush history:

- No total flush counter
- No last-flush timestamp across reboots (schedule restarts after power loss)
- Relay always starts OFF
- Interval/duration numbers reset to defaults on reboot unless you re-add `restore_value`

## Troubleshooting

- **Solid red**: Valve relay is on (flushing)
- **Flashing blue**: WiFi problem while idle
- **Solid blue**: Connected and idle
- **No auto-flush**: Check UV Cooling Enabled and flush interval

Logs: `esphome logs water-flush-valve.yaml` or device web UI.
