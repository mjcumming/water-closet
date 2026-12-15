# Water system in Home Assistant

The cabin Home Assistant runs the water system in use: it chooses the mode, sequences the pump, tank heater, UV lamp and ice maker, schedules the Away flush and sends the alerts. Each device is a separate ESPHome relay with no knowledge of the others, so every interlock below lives in Home Assistant. The home Home Assistant takes no part.

The logic is in `packages/water_system_modernized.yaml` on the cabin instance, with status templates in `templates/water_system_status.yaml`, filter and UV life in `templates/big_blue_filters.yaml` and `templates/uv_light_bulb_life.yaml`, and the dashboard in `water_system_dashboard.yaml`. Copies are under `cabin/` in the `home-assistant-config` repository. This page describes those files as of 2026-12-14.

Room heat is separate: [room-heat.md](room-heat.md).

## Water path

Pump, spin filter, three Big Blue housings (sediment, polish, carbon), UV sterilizer, then the fourth Big Blue (tannin). Two flush valves discharge outside: one at the spin filter, one on the UV side. The UV-side valve draws water through all four Big Blue housings.

## Devices

| Device | Home Assistant entity | Page |
|---|---|---|
| Well pump relay | `switch.waterpump_power` | [device-pump.md](device-pump.md) |
| Tank heater relay | `switch.waterheater_power` | [device-tank-heater.md](device-tank-heater.md) |
| UV lamp (Sonoff S31 plug with power metering) | `switch.uv_light_uv_light_power` | [UV lamp](#uv-lamp) below |
| Ice maker (Sonoff S31 plug with power metering) | `switch.ice_maker_ice_maker_power` | [Interlocks](#interlocks-and-corrections) below |
| UV-side flush valve | `switch.uv_water_flush_valve_uv_cooling_enabled`, `button.uv_flush_valve_manual_flush_now` | [device-uv-flush-valve.md](device-uv-flush-valve.md) |

The spin-filter flush controller is no longer in Home Assistant, and nothing flushes the spin filter automatically.

## Modes

`input_select.water_system_mode` holds the mode. Changing it runs `script.water_system_apply_mode`.

| Mode | Use | Pump | Heater and ice maker | UV lamp | UV cooling flush |
|---|---|---|---|---|---|
| Normal | Cabin in use | On | On once the pump reports on | On 60 s later, if the mode is still Normal and the pump is on | Enabled |
| Away | Cabin empty | Off, except during the Away flush | Off | Off after 60 s | Disabled |
| Winter | Winterized; the breaker may be off | Off | Off | Off after 60 s | Disabled |
| Shutdown/Maintenance | Work that needs water pressure | On | Off | Off after 60 s | Disabled |

In Normal the script turns the pump on and waits up to 2 minutes for `switch.waterpump_power` to report on. If it doesn't, nothing else is energized and a "pump not confirmed" alert goes out.

The UV lamp is switched about 60 seconds after the other loads, and only if the mode hasn't changed in the meantime. A quick mode bounce therefore doesn't cycle the lamp.

A real mode change (old and new state differ) sends a notification that lists any offline controllers; in Normal it also gives the UV hours left. Re-applying the same mode, the re-apply at Home Assistant start, and drift corrections don't announce a mode change.

## Choosing the mode

The mode is set by hand from the Water System dashboard or the Home Assistant UI. It isn't exposed to any voice assistant on the cabin, and no automation changes it. The cabin mode (In use, Away, Winter) sets the water mode, and holds it in Winter (D63).

Two automations used to move between Normal and Away from cabin occupancy. They triggered on `binary_sensor.cabin_occupancy`, which no longer existed, so they last ran in September 2026. They were deleted on 2026-12-14 ahead of the water system revamp (D61).

Starting the system from Winter or Shutdown/Maintenance is a manual step, so the tank can be primed before the heater is allowed on.

## Winter protection

In Winter every load is off, and nothing in Home Assistant turns one on. If the pump, tank heater, UV lamp, ice maker or UV cooling flush turns on anyway, "Winter Loads Off Immediately" turns it straight back off and sends an alert (D62).

None of the water relays is exposed to a voice assistant, on the cabin or through the home Home Assistant, which mirrors the pump and tank heater as `switch.cabin_waterpump_power` and `switch.cabin_waterheater_power`. The ice maker is on the cabin's Assist for summer use and is caught by the same automation in Winter.

While the cabin mode is Winter, the water mode can't be changed: any change is put back to Winter. A water load on in Winter also raises a Homeostatic alert, and the room is watched for falling below 5 °C.

Two gaps remain. Each relay's physical button works with no interlocks, and so does every device while Home Assistant is down. Only the breaker guarantees that nothing turns on, so a winter lock is still an open item (see [Open questions](#open-questions)).

## Away flush

Away is off at rest. At `input_datetime.water_away_flush_morning` (03:00) and `input_datetime.water_away_flush_afternoon` (15:00), `script.water_system_run_away_flush` runs if the mode is still Away:

1. Set `input_boolean.water_system_away_flush_active` on.
2. Turn the heater, ice maker, UV lamp and UV cooling flush off.
3. Turn the pump on and wait up to 2 minutes for it to report on.
4. If the mode is still Away and the pump is on, set the UV flush valve's duration to 300 s, press its flush button and wait 5 minutes 5 seconds. The valve times the run itself. If the valve's maximum duration were below 300 s, the script would run ten 30-second flushes instead.
5. Put the valve's duration back to its value before the run.
6. Turn the pump off and clear the flush flag.

If the pump doesn't confirm or the mode changed, the flush is skipped with an alert and the pump is turned off. A watchdog turns the pump off and clears the flag if the flag stays on for 20 minutes.

The old spec estimated about 3 gallons per minute through the UV-side valve, so about 15 gallons per run. That figure hasn't been measured.

## Interlocks and corrections

| Automation | What it does |
|---|---|
| Prevent heater, ice maker or UV on without pump | If any of them turns on while the pump is off, it is turned straight back off, with an alert. This also catches a device that comes back from unavailable as on. |
| Pump known off | If the pump is off for 3 minutes in Normal or Shutdown/Maintenance, the heater and ice maker go off, then the UV lamp a minute later, with an alert. |
| Pump unavailable | If the pump relay is unavailable for 10 minutes outside Winter, an alert says its state can't be verified. Nothing is shut down. |
| Winter loads off | In Winter, the pump, tank heater, UV lamp, ice maker or UV cooling flush is turned straight back off as soon as it turns on, with an alert. |
| Safe-off drift | In Away or Winter, if the pump, heater, UV lamp or ice maker stays on for 2 minutes outside an Away flush, the mode is re-applied, with an alert. |
| Shutdown/Maintenance loads | In Shutdown/Maintenance, if the heater, UV lamp or ice maker stays on for 2 minutes, the mode is re-applied, with an alert. |

Nothing corrects drift in Normal. A load that is off in Normal stays off until someone turns it on or the mode is applied again; automation never energizes the system to fix drift.

The ice maker plug has its own seasonal lockout. From October to April it turns itself back off when switched on from Home Assistant, unless `select.ice_maker_season_mode` is set to Override (Emergency), and it switches off at midnight on October 1. Its physical button bypasses the lockout.

## Alerts

`script.water_system_notify` sends every alert as a persistent notification and through `notify.notify`. When `notify.cabin_kitchen_announce` is available it also speaks the message on the cabin kitchen Echo.

| Alert | When |
|---|---|
| Mode change | Real change of `input_select.water_system_mode` |
| Pump not confirmed | Normal requested and the pump didn't report on within 2 minutes |
| Away flush skipped, Away flush watchdog | See [Away flush](#away-flush) |
| Heater, ice maker or UV blocked; pump off; pump unavailable; drift corrected; maintenance load corrected | See [Interlocks](#interlocks-and-corrections) |
| Device offline | Pump, UV lamp, heater, ice maker or UV flush valve unavailable for 10 minutes, outside Winter. Nothing is shut down. |
| UV issue | UV health alarm on for 1 minute, bulb replacement due, or UV power below 50 W for 2 minutes while the lamp is on |

`binary_sensor.water_system_device_offline` is on while any of those five devices is unavailable.

In Winter the breaker may be off, so unavailable pump and heater states are expected and the offline alerts are suppressed.

## Filters

| Housing | Cartridge | Expected life | Change date | Life remaining |
|---|---|---|---|---|
| BB #1 sediment | Pentair DGD-7525-20 (75→25 µm) | 730 days | `input_datetime.bb1_sediment_changed` | `sensor.bb1_sediment_life_remaining` |
| BB #2 polish | Pentair DGD-5005-20 (50→5 µm) | 730 days | `input_datetime.bb2_polish_changed` | `sensor.bb2_polish_life_remaining` |
| BB #3 carbon | Pentair Pentek GAC-20BB | 365 days | `input_datetime.bb3_carbon_changed` | `sensor.bb3_carbon_life_remaining` |
| BB #4 tannin | Max Water 20" × 4.5" tannin-reduction resin | 730 days | `input_datetime.bb4_tannin_changed` | `sensor.bb4_tannin_life_remaining` |

All four cartridges were installed on 2026-05-29. Life remaining counts down linearly from the change date; there is no flow meter. When you change a cartridge, set its date on the dashboard.

The automation "Filter Life Warning - Normal Mode Only" in `automations.yaml` would alert when a filter stays below 10 % for 24 hours in Normal. It is turned off.

## UV lamp

The lamp is a UV Pure Cactus 9 on a Sonoff S31 plug (`esphome/uv-light.yaml`). It draws about 80 W when healthy.

- `binary_sensor.uv_light_uv_light_health_alarm` turns on when the lamp is switched on but draws under 40 W for 30 seconds, once the plug has been up for 2 minutes.
- `sensor.uv_light_total_operating_hours` is counted on the plug, one hour for each hour the relay is on, and saved to flash once a day.
- `binary_sensor.uv_light_uv_bulb_replacement_due` turns on at 9,000 hours.
- `sensor.uv_bulb_life_remaining` is the percentage left of 8,760 hours, computed in Home Assistant.
- `sensor.uv_light_uv_light_health_status` is power as a percentage of 80 W while the lamp is on.

After replacing the bulb, use **Reset UV Hours** on the dashboard, which sets `number.uv_light_set_operating_hours` to 0. The plug's button toggles the lamp.

## Dashboard

The Water System dashboard (`water-system`) has:

- the mode and a short summary of the modes
- "What the system is doing": `sensor.water_pump_status`, `sensor.water_uv_status`, `sensor.water_heater_status` and `sensor.water_ice_maker_status`, which compare each relay with what the mode wants (for example "Off — waiting for pump", "UV delay — turning on", "On — mode wants OFF")
- the four relays, tap to toggle
- UV health and the hour reset, filter change dates and cartridge part numbers
- Away flush times and the flush flag, the UV flush valve settings and manual flush
- the water closet room heater thermostat
- a Diagnostics view with Wi-Fi signal for each device, the device-offline sensor and the ice maker cycle count

Toggling a relay is an override; the interlocks and drift corrections above still apply.

## After a power cut or device loss

Each relay keeps its own state across a power cut. The pump, heater and ice maker restore their last state (off if none is saved), the UV lamp restores its last state (on if none is saved), and the flush valve always starts closed. The ice maker's seasonal lockout still applies.

When Home Assistant starts, it waits 20 seconds and re-applies the stored mode without announcing it. In Normal that means pump first, then heater and ice maker once the pump reports on, then the UV lamp. In the other modes the loads are set as the mode requires.

Nothing re-applies the mode when a single device reconnects while Home Assistant keeps running. The automations "Water Heater: Reconcile on Pump On" and "Reconcile on Device Online" were never enabled and were deleted on 2026-12-14. A heater, ice maker or UV lamp that comes back on while the pump is off is turned off by the interlocks, and in Away and Winter the drift correction catches anything left on.

If Home Assistant is down, the devices hold their states and their physical buttons work with no interlocks.

Software can't see the tank level. For a seasonal start, keep the mode in Winter or Shutdown/Maintenance until the tank is full, then set Normal.

## Open questions

- **Winter lock.** Winter should mean the water loads can't run at all until someone deliberately leaves Winter. Home Assistant now turns any load straight back off, but the relay buttons and a Home Assistant outage bypass it. Should the revamp power the relays down at the breaker for winter, with an alert if any of them comes back online? The cabin-wide mode (In use, Away, Winter) that sets the water mode is ADR-005 in `home-assistant-config`.
- **Spin filter flush.** The spin-filter flush controller has no entities on the cabin, but `esphome/spin-filter-controller.yaml` is still there. Is the device still powered and flushing on its own timer, or is the spin filter now flushed by hand?
- **Two alerts for one offline pump.** The pump unavailable alert and the device offline alert both fire after 10 minutes. Is one of them redundant?
- **UV bulb life.** The plug flags replacement at 9,000 hours; Home Assistant counts life against 8,760 hours (12 months). Which is meant?
- **Filter life warning.** The automation is off. Should filter alerts be on?
- **Voice.** The old page described voice commands for the mode, but the mode isn't exposed to any voice assistant on the cabin. Is voice control wanted?
- **Kitchen announcements.** `notify.cabin_kitchen_announce` was unavailable on 2026-12-14, so alerts weren't being spoken. Is that expected while the cabin is empty?
