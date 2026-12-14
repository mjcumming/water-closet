# Cabin Water System

This document defines the desired cabin water system behavior. These automations
belong on the **cabin Home Assistant instance**, where the water hardware and
ESPHome devices live.

Queen Home Assistant should not be a second control brain for this system.
Queen may provide Alexa announcements, voice exposure, and notification relay,
but mode decisions, pump/heater/UV/ice-maker control, and scheduled flushes
should run on cabin HA.

Room heat for the water closet is a separate page: [room-heat.md](room-heat.md).

The entity IDs below were written from the home instance's view, with a `cabin_` prefix. On the cabin instance most have no prefix (for example `switch.waterpump_power`, `input_select.water_system_mode`). [ha-water-system.md](ha-water-system.md) is the current description; this page is kept until the two are merged.

## Entities

Core cabin-side controls:

- `input_select.cabin_water_system_mode`
- `switch.cabin_waterpump_power`
- `switch.cabin_waterheater_power`
- `switch.cabin_uv_light_uv_light_power`
- `switch.cabin_ice_maker_ice_maker_power`

Away flush controls:

- `switch.cabin_spin_filter_flush_flush_valve`
- `switch.cabin_uv_water_flush_valve_uv_cooling_valve`
- `input_datetime.cabin_water_away_flush_morning`
- `input_datetime.cabin_water_away_flush_evening`
- `input_boolean.cabin_water_system_away_flush_active`

Monitoring:

- `binary_sensor.cabin_flatrockpoint_recent_activity`
- `binary_sensor.cabin_water_system_mode_drift`
- `binary_sensor.cabin_uv_light_uv_light_health_alarm`
- `binary_sensor.cabin_uv_light_uv_bulb_replacement_due`

Important: the two valve entities above must be available on cabin HA for Away
filter flushing to physically run. The UV flush path pulls across all four
filter housings. The spin flush is upstream of the filter stack.

## Modes

| Mode | Goal | Pump | Hot water | UV lamp | Ice maker | Flush behavior |
| --- | --- | --- | --- | --- | --- | --- |
| `Normal` | Cabin in use | ON | ON | ON after delay | ON | Normal device automation allowed |
| `Away` | Cabin empty, filter stack exercised | OFF at rest | OFF | OFF after delay | OFF | Twice daily scheduled flush |
| `Winter` | Water system off/winterized and possibly de-powered | OFF or unavailable | OFF or unavailable | OFF or unavailable | OFF or unavailable | None |
| `Shutdown/Maintenance` | Pressure available for work | ON | OFF | OFF after delay | OFF | Manual only |

`Winter` is intentionally different from the other modes. The pump/heater
breaker may be off as a physical safety layer, so unavailable pump/heater states
are expected and should not cause drift correction or offline alerts.

## Away Flush

Away mode is not simply off. It is off at rest, then exercises the water path
twice daily:

1. Confirm mode is still `Away`.
2. Turn pump on.
3. Flush the spin filter for 30 seconds.
4. Run the UV cooling/flush valve for 5 minutes.
5. Turn the pump back off.
6. Keep hot water, UV lamp, and ice maker off.

The UV flush moves about 3 gallons per minute, so a 5 minute flush moves about
15 gallons across all four filter housings. No separate arrival flush is planned.

## UV Cycling Rule

The UV lamp should not be switched in the same instant as a mode change. Mode
scripts first set the non-UV loads, wait about 60 seconds, then set the UV lamp
for the selected mode. This prevents quick mode bounces from rapidly cycling the
UV lamp.

## Notifications

Real water mode changes produce both:

- a Home Assistant notification from cabin HA
- a spoken announcement on Queen's `media_player.cabin_kitchen_cabin_kitchen`

Re-applying the same mode, startup reconciliation, and drift correction should
not produce a mode-change announcement.

Cabin HA should initiate the notification/announcement when the real mode
changes. Queen may speak the Alexa message, but Queen should not decide or
enforce the water mode.

Drift correction must not energize the system into `Normal`. If `Normal` or
`Shutdown/Maintenance` drifts, Home Assistant should notify instead of turning
pump/heater/UV/ice maker on. Automatic drift correction may only re-apply
safe-off modes like `Away` and `Winter`.

## Pump Edge Cases

Known pump-off and pump-unavailable are treated differently:

- If the pump is explicitly `off` for 3 minutes while the selected mode expects
  pump pressure (`Normal` or `Shutdown/Maintenance`), Home Assistant turns off
  dependent loads: hot water, UV lamp, and ice maker. It then sends a Home
  Assistant notification and Alexa announcement.
- If the pump controller/status is `unavailable`, Home Assistant waits 10
  minutes, then notifies and announces that pump state cannot be verified. It
  does not turn devices off solely because a pump entity is unavailable.
- `Normal` mode does not energize hot water, UV, or ice maker unless the pump is
  known on from either the command switch or pump status sensor.
- In `Winter`, pump/heater unavailable states are expected because the breaker
  may be off. No pump-offline alert should fire in `Winter`.
- Scheduled Away flushes are skipped if pump or valve controls are unavailable.

## Occupancy Automation

Topomation is allowed to automate only this path:

- `Normal` -> `Away` when `binary_sensor.cabin_flatrockpoint_recent_activity`
  turns off.
- `Away` -> `Normal` when recent activity returns.

Topomation must not override `Winter` or `Shutdown/Maintenance`.
