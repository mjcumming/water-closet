# Tank heater relay

An ESP-01 (ESP8266, 1 MB flash) relay board that switches the hot-water tank heater, built the same way as the [pump relay](device-pump.md). ESPHome config: `esphome/water-heater.yaml` on the cabin Home Assistant, with `esphome/packages/common.yaml`. Device name `waterheater`; it was at 192.168.4.24 on 2026-12-14.

## Hardware

| GPIO | Function |
|---|---|
| GPIO15 | Heater relay |
| GPIO13 | Push button |
| GPIO02 | Blue LED, Wi-Fi status (active low) |

## Home Assistant entities

- `switch.waterheater_power`: the relay. What Home Assistant shows is what is energized.
- Diagnostics from `common.yaml`: `sensor.waterheater_water_tank_heater_wifi_signal`, uptime, IP address, SSID, MAC address, ESPHome version and `button.waterheater_water_tank_heater_restart`.

## Button and LED

The button toggles the relay with no checks. The blue LED is steady while Wi-Fi is connected and blinks once a second while it isn't. There is no relay LED.

## Power restore and the pump

The relay restores its last state from flash (`RESTORE_DEFAULT_OFF`). The device knows nothing about the pump or the tank level: the rule that the heater is off whenever the pump is off, and the startup order after a power cut, are in Home Assistant. See [ha-water-system.md](ha-water-system.md), in particular "After a power cut or device loss".

Software can't tell whether the tank is full. During a seasonal fill, keep the water mode in Winter or Shutdown/Maintenance and set Normal only once the tank is full.
