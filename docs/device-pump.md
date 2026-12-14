# Well pump relay

An ESP-01 (ESP8266, 1 MB flash) relay board that switches the well pump. ESPHome config: `esphome/water-pump.yaml` on the cabin Home Assistant, with the shared cabin settings from `esphome/packages/common.yaml`. Device name `waterpump`; it was at 192.168.4.45 on 2026-12-14.

## Hardware

| GPIO | Function |
|---|---|
| GPIO15 | Pump relay |
| GPIO13 | Push button |
| GPIO16 | Red LED, follows the relay |
| GPIO02 | Blue LED, Wi-Fi status (active low) |

## Home Assistant entities

- `switch.waterpump_power`: the relay. This is the commanded state; there is no sensor for whether the motor is running.
- Diagnostics from `common.yaml`: `sensor.water_pump_water_pump_wifi_signal`, uptime, IP address, SSID, MAC address, ESPHome version and `button.water_pump_water_pump_restart`.

There is no separate online sensor; Home Assistant shows the switch as unavailable when the device is offline.

## Button and LEDs

The button toggles the relay with no checks, whether or not Home Assistant or Wi-Fi is up. The red LED is on while the relay is on. The blue LED is steady while Wi-Fi is connected and blinks once a second while it isn't.

## Power restore

The relay restores its last state from flash (`RESTORE_DEFAULT_OFF`: off only if no state is saved). A pump that was on when the breaker went off comes back on with the breaker. At seasonal shutdown, set the mode to Winter so the pump is off before the breaker goes off. Before turning the breaker back on, check that the filters are in and the valves are set.

The pump interlocks and mode logic are in Home Assistant: see [ha-water-system.md](ha-water-system.md).
