> Copied from the cabin instance's `/config/esphome/README_spin_filter_flush_valve.md` on 2026-12-14. The cabin may have changed since.

# Spin Filter Flush Valve Controller

ESPHome configuration for automated spin-filter flushing on a SONOFF Basic R2.

## Device Information

- **Device**: SONOFF Basic R2 10A
- **Microcontroller**: ESP8266 (1MB Flash)
- **Configuration File**: `spin-filter-controller.yaml`
- **Purpose**: Periodically flush the spin filter using local timed control

## Features

- **On-device scheduling**: Flushes on a configurable interval when Auto Flushing is enabled
- **Manual flush**: Physical button or Home Assistant button
- **No direct valve switch in HA**: Relay is internal; flushes are always timed
- **Boot state**: Relay always OFF after power-up
- **Bi-color LED**: Red follows relay; blue shows WiFi status

## Hardware (SONOFF Basic R2)

| Pin | Function |
| --- | --- |
| GPIO12 | Relay (red LED follows relay in hardware) |
| GPIO13 | Blue LED (software, active-low) |
| GPIO0 | Manual flush button |

## LED Indicator

| State | Appearance |
| --- | --- |
| Flushing | Solid red (relay on, blue off) |
| WiFi connected, idle | Solid blue |
| WiFi disconnected, idle | Flashing blue |

## Home Assistant Entities

| Entity | Purpose |
| --- | --- |
| `switch.spin_filter_flush_auto_flushing_enabled` | Enable/disable auto-flush |
| `number.spin_filter_flush_flush_interval` | Minutes between auto-flushes (30-720, default 240) |
| `number.spin_filter_flush_flush_duration` | Seconds per flush (5-300, default 30) |
| `button.spin_filter_flush_manual_flush_now` | Run one flush now |

Diagnostics from `common.yaml`: WiFi signal, uptime, IP, restart button.

## Operation

1. Turn on **Auto Flushing Enabled** for automatic spin-filter flushes.
2. Set **Flush Interval** and **Flush Duration** as needed.
3. Use **Manual Flush Now** or the physical button for an immediate flush.
4. Water-system mode automations can enable/disable Auto Flushing; they do not drive the relay directly.

## Installation

```bash
esphome run spin-filter-controller.yaml
```

Uses `secrets.yaml` via `common.yaml` for WiFi and API keys.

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
- **No auto-flush**: Check Auto Flushing Enabled and flush interval

Logs: `esphome logs spin-filter-controller.yaml` or device web UI.
