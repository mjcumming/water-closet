# UV-side flush valve

A Sonoff Basic R2 (ESP8266, 1 MB flash) that opens the flush valve on the UV side of the water path. Water flushed there is drawn through all four Big Blue housings and discharges outside. ESPHome config: `esphome/water-flush-valve.yaml` on the cabin Home Assistant, with `esphome/packages/common.yaml`. Device name `uv-flush-valve`; it was at 192.168.4.39 on 2026-12-14.

The valve does two jobs:

- In Normal, short timed flushes (3 s every 120 minutes by default) keep fresh water moving through the UV sterilizer so the water in it doesn't overheat. Home Assistant turns this on and off with the UV Cooling Enabled switch.
- In Away, Home Assistant's Away flush sets a 300 s duration and presses the flush button twice a day to exchange the water in the filter housings. See [ha-water-system.md](ha-water-system.md).

## Hardware

| Pin | Function |
|---|---|
| GPIO12 | Valve relay; the red LED follows it in hardware |
| GPIO13 | Blue LED (active low) |
| GPIO0 | Push button |

## Home Assistant entities

| Entity | Purpose |
|---|---|
| `switch.uv_water_flush_valve_uv_cooling_enabled` | Turns the timed cooling flushes on or off |
| `number.uv_water_cooler_flush_interval` | Minutes between cooling flushes, 30–180 in steps of 10, default 120 |
| `number.uv_water_flush_valve_flush_duration` | Seconds per flush, 1–300, default 3. Used by both the timed flushes and the flush button. |
| `button.uv_flush_valve_manual_flush_now` | One flush now, for the set duration |

Diagnostics come from `common.yaml` (`sensor.uv_flush_valve_uv_flush_valve_wifi_signal`, uptime, IP address and so on). The device also reports `binary_sensor.uv_flush_valve_uv_flush_valve_status`, which is not in the current config.

The relay itself is internal, so Home Assistant can't hold the valve open: every flush is timed on the device and ends on its own.

## Button and LEDs

The button runs one flush for the set duration. A flush started while another is running restarts the timer. While flushing, the LED is red and the blue LED is off. When idle, blue is steady with Wi-Fi and blinks once a second without it.

## After a restart

- The valve always starts closed.
- The interval and duration go back to 120 minutes and 3 s; they are not saved.
- UV Cooling Enabled restores its last state (on if none is saved).
- The interval timer starts again from boot, so the first cooling flush comes one interval after a restart.
- The API reboot timeout is off, so the device keeps running its timed flushes without Home Assistant.

## Notes

The config's `use_address` for OTA uploads points at an old network; on 2026-12-14 the device was on the current cabin network at a different address. Correct the address before the next OTA upload, or the upload will look for the wrong host.
