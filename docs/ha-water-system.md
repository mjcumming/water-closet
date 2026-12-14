> Copied from the cabin instance's `/config/water_system_readme.md` on 2026-12-14. The cabin may have changed since.

# Water System Automation Documentation

## Current Design - 2026-09-20

Cabin Home Assistant is the only control brain for the water system. Queen/Home
HA may provide the Alexa notification path, but Queen must not decide or enforce
water mode.

The active implementation lives in `packages/water_system_modernized.yaml`.
Older water automations still present in `automations.yaml` are retained for
history/UI reference but have `initial_state: false` and should not be used.

Authoritative modes:

| Mode | Purpose | Pump | UV Light | Hot Water | Ice Maker | Flush |
|------|---------|------|----------|-----------|-----------|-------|
| **Normal** | Cabin in use | ON | ON after 60s delay | ON after pump confirmed | ON after pump confirmed | Spin auto-flush and UV cooling enabled |
| **Away** | Cabin empty, filters exercised | OFF at rest | OFF after 60s delay | OFF | OFF | Twice daily HA scheduled UV-side flush |
| **Winter** | System winterized / breaker may be off | OFF or unavailable | OFF or unavailable | OFF or unavailable | OFF or unavailable | None |
| **Shutdown/Maintenance** | Pump pressure available for work | ON | OFF after 60s delay | OFF | OFF | Manual only |

Away mode runs a twice-daily UV-side filter exercise:

1. Confirm mode is still `Away`.
2. Turn pump on.
3. Keep the UV lamp off.
4. Trigger UV flush for 5 minutes.
5. Restore UV flush duration to its normal 3 second value.
6. Turn pump back off and leave UV, hot water, and ice maker off.

The UV flush valve ESPHome duration range is 1-300 seconds so the ESP device
times the 5-minute valve run locally. The UV flush path pulls water across the
four Big Blue filter housings and is the primary anti-stagnation flush while
the cabin is away. The spin flush is upstream of that filter stack and remains
available through its normal auto-flush behavior in Normal mode.

Cabin occupancy (`binary_sensor.cabin_occupancy`) is the only automatic water-mode
signal. Do not use property-wide recent activity, outdoor cameras, or grounds
motion for water mode.

Automatic occupancy path:

- `Normal` -> `Away` when cabin occupancy has stayed off for **48 hours**.
  Day trips and other brief vacant periods do not turn the water off.
- `Away` -> `Normal` when cabin occupancy turns on.

Hard rule: **no automation may set Normal from a fully-off mode.**
`Winter` and `Shutdown/Maintenance` are never changed by occupancy. Starting
the plant from Winter (or any fully-off / maintenance state) is **manual only**
(water dashboard, HA UI, or voice). Occupancy must not override those modes.

UV switching is intentionally delayed about 60 seconds after mode changes. This
avoids rapid UV lamp cycling during mode changes or brief state bounces.

Pump/offline edge cases:

- If the pump is known OFF for 3 minutes in `Normal` or
  `Shutdown/Maintenance`, Cabin HA turns off dependent loads and notifies.
- If the pump controller is unavailable for 10 minutes, Cabin HA notifies but
  does not infer that the system must be shut down solely from Wi-Fi loss.
- In `Winter`, unavailable pump/heater states are expected because the breaker
  may be physically off.

Mode changes and UV/pump safety events send a Home Assistant notification and a
spoken kitchen Alexa announcement through `notify.cabin_kitchen_announce`.

## System Overview

This Home Assistant automation system manages a comprehensive water treatment and distribution system located in the water closet area. The system ensures safe, filtered, UV-sterilized water delivery while providing robust safety monitoring and automated controls.

## Water System Components

### Main Components

1. **Water Pump** - Primary water circulation and pressure system
2. **UV Water Flush Valve** - UV sterilization system with integrated flush valve control
3. **Hot Water Heater** - Water heating system for domestic hot water
4. **UV Light Power** - UV sterilization lamp control and monitoring
5. **Ice Maker Power** - Ice maker system control and power management

### Big-Blue Filter Stack

Current cartridge order, upstream to downstream:

1. **BB #1 Sediment** - Pentair DGD-7525-20 dual-gradient sediment filter (75→25 µm)
2. **BB #2 Polish** - Pentair DGD-5005-20 dual-gradient sediment filter (50→5 µm)
3. **BB #3 Carbon** - Pentair Pentek GAC-20BB carbon cartridge
4. **BB #4 Tannin** - Max Water 20" × 4.5" tannin-reduction resin cartridge

Current set installed: **2026-05-29**.

### Technical Specifications

- **Integration**: ESPHome (ESP01_1M microcontrollers)
- **Manufacturer**: Espressif
- **Network**: 192.168.6.x subnet
- **UV System**: UV Pure Cactus 9 (12-month bulb replacement cycle)
- **Normal UV Power Draw**: ~80W (healthy operation), >50W indicates bulbs OK
- **Location**: Water Closet area

## System Modes

The water system operates in 4 distinct modes: **Normal**, **Away**,
**Winter**, and **Shutdown/Maintenance**. The older `Closed`, `Maintenance`, and
`Watering` modes have been retired.

## Safety Features

### Core Safety Rules

1. **Delayed UV Switching**: Mode changes wait about 60 seconds before setting the UV lamp state.
2. **Pump Gate**: Normal mode turns heater and ice maker on only after the pump is confirmed ON.
3. **Away Safe-Off**: Away mode keeps pump, UV, heater, and ice maker OFF except during the scheduled flush.
4. **Winter Physical Safety**: Pump/heater unavailable states are expected in Winter because the breaker may be off.
5. **Pump Known-Off Protection**: If pump is known OFF for 3 minutes in a pump-required mode, dependent loads are turned off.
6. **Pump Offline Policy**: Pump/controller unavailable alerts notify but do not infer a shutdown solely from Wi-Fi loss.
7. **UV Health Alerts**: UV health alarm, bulb due, and low power while UV is ON notify HA and announce on kitchen Alexa.

### Hot Water Heater Recovery Policy

Home Assistant **Water System Mode** is authoritative for heater intent:

| Mode | Heater desired power | After power fail / reboot |
|------|----------------------|-------------------------|
| **Normal** | ON (via startup/reconcile automations) | HA turns pump on, waits for pump ON, then turns heater ON; ESP relay follows after boot grace + pump gate |
| **Away**, **Winter**, **Shutdown/Maintenance** | OFF | Mode automations keep heater off |
| **HA unavailable** | OFF on device unless physical button used | Physical button is fully manual (no checks) |

**Seasonal startup:** Keep mode **Winter** or **Shutdown/Maintenance** until the tank is primed, then set **Normal**. Do not rely on restored heater state during fill.

See [device-tank-heater.md](device-tank-heater.md) for ESP relay logic and physical button behavior.

### UV Bulb Health Monitoring

- **Normal Operation**: >50W power consumption
- **Warning Threshold**: <50W when system should be active (Normal mode only)
- **Replacement Schedule**: Every 12 months (8,760 hours)
- **Health Status**: Calculated as percentage of expected 80W nominal draw
- **Protection**: UV state changes are delayed after mode changes to reduce rapid cycling.

## Voice Control

The system supports voice commands through Home Assistant's voice integration:

### Voice Commands
- **"Hey Google, set water system mode to Normal"**
- **"Hey Google, set water system mode to Away"**
- **"Hey Google, set water system mode to Winter"**
- **"Hey Google, set water system mode to Shutdown/Maintenance"**

### Implementation
- Uses `input_select.water_system_mode` entity directly
- No additional scripts required
- Works with Google Assistant, Amazon Alexa, and other voice platforms
- Minimal configuration and maintenance

## System Controls

### Manual Controls

- **Mode Selection**: Use Home Assistant UI or voice commands
- **Individual Device Controls**: Available through Home Assistant interface
- **Filter Life Dashboard**: Monitor and update filter replacement dates

### Automated Features

- Mode-specific device control with delayed UV switching
- Low-UV-power alerts in Normal mode only
- Device-offline detection with Winter-mode suppression
- Away-mode scheduled UV-side flush via HA script and ESPHome timed valve runs
- Power consumption monitoring
- Startup/shutdown sequencing with UV protection
- Hot-water tank fill verification process
- UV bulb life tracking (hours + health-percentage)

## Safety Notifications

### Normal Mode Alerts (App Notifications)

- UV Light power consumption below threshold
- UV Light health alarm triggers
- Filter life below 10% remaining
- System component failures
- Hot water tank verification timeout

### Critical Alerts (All Modes)

- Any device goes offline
- System component failures
- Emergency shutdown events

### Maintenance Reminders

- UV bulb replacement (annual)
- Filter maintenance schedules
- System health checks

## Away Mode Integration

When `input_select.water_system_mode` is set to "Away":

- Water system enters minimal operation mode
- On-device flush controllers can maintain line health when enabled
- UV light remains OFF during flushes
- Cabin occupancy on restores **Away → Normal**
- Cabin occupancy does **not** restore Winter or Shutdown/Maintenance to Normal

## File Structure

Active water-system logic lives in `packages/water_system_modernized.yaml`.
The disabled legacy mode, safety, and UV-warning automations were removed from `automations.yaml`. Filter-life warning and the heater-reconnect recovery automations are still there, with `initial_state: false`.

| id/script | Purpose |
|----|---------|
| `script.water_system_apply_mode` | Apply Normal, Away, Winter, or Shutdown/Maintenance |
| `script.water_system_run_away_flush` | Pump + 5m UV-side flush |
| `script.water_system_notify` | HA notification and kitchen Alexa announcement |
| `water_system_modernized_apply_selected_mode` | Apply and announce real mode changes |
| `water_system_modernized_topomation_away` | Normal -> Away after `binary_sensor.cabin_occupancy` stays off for 48 hours |
| `water_system_modernized_topomation_return_normal` | Away -> Normal when cabin occupancy turns on. Never from Winter or Shutdown/Maintenance |
| `water_system_modernized_scheduled_away_flush` | Twice daily Away UV-side flush |
| `water_system_modernized_pump_known_off_protect_dependents` | Pump known OFF protection |
| `water_system_modernized_pump_unavailable_alert` | Pump offline notification without forced shutdown |
| `water_system_modernized_uv_error_alert` | UV issue notification and Alexa announcement |
## Entities Used

### Input Selects

- `input_select.water_system_mode` - Water-system operating mode (`Normal`, `Away`, `Winter`, `Shutdown/Maintenance`).

### Water System Devices (ESPHome)

- `switch.waterpump_power` - Main water pump control
- `switch.uv_light_uv_light_power` - UV sterilization light
- `switch.waterheater_power` - Hot water heater desired power
- `switch.ice_maker_ice_maker_power` - Ice maker power control
- `switch.uv_water_flush_valve_uv_cooling_enabled` - UV flush on-device auto-flush control

### Sensors

- Power consumption sensors for all devices
- WiFi signal strength monitoring
- System status and health indicators
- UV light health alarm and status sensors
- `sensor.uv_light_total_operating_hours` – cumulative UV lamp hours
- `sensor.uv_light_uv_light_health_status` – calculated bulb-life percentage
- `sensor.ice_maker_total_cycles_completed` – lifetime ice-maker cycles
- `binary_sensor.cabin_occupancy` – cabin occupied/vacant; only automatic water-mode input (Away after 48 hours vacant)
- `binary_sensor.flatrockpoint_recent_activity` – property activity linger; weather alerts only, not water mode

## Usage Instructions

### Normal Operation

1. Set `Water System Mode` to **Normal** when you arrive, or let cabin occupancy restore **Away → Normal**. Pump turns on first; heater and ice maker wait for pump confirmation; UV turns on after the mode-change delay.
2. Set **Away** when leaving for a long stretch, or let the cabin stay vacant for **48 hours** to move **Normal → Away**. Brief unoccupied periods do not shut the water off. The system is off at rest and runs the scheduled filter exercise twice daily.
3. Set **Winter** for seasonal shutdown/winterized state. Pump/heater devices may be physically de-powered at the breaker and unavailable states are expected. Occupancy will not take the system out of Winter — set Normal yourself when the plant is ready.
4. Set **Shutdown/Maintenance** for pump-only maintenance work. Occupancy will not exit this mode.

### Mode Transitions

- **Cabin occupancy**: The cabin going vacant does **not** immediately turn
  water off. `binary_sensor.cabin_occupancy` must stay off for **48 hours**
  before **Normal → Away**. Occupied cabin moves **Away → Normal** only.
- **Off → Normal is never automatic**: If the mode is **Winter** or
  **Shutdown/Maintenance**, occupancy does nothing. Set **Normal** from the
  water dashboard, HA UI, or voice. There is no Home Assistant rule that
  turns a fully-off water system to Normal.
- **Not used for water mode**: `binary_sensor.flatrockpoint_recent_activity`
  (property linger / cameras). That sensor remains for weather alerts only.
- **UV Protection**: Mode changes wait about 60 seconds before setting UV state.
- **Sequenced Startup**: Normal mode starts pump first, then heater/ice maker, then UV.
- **Manual Override**: Individual device controls remain visible, but safe-off and pump-gate automations may correct unsafe states.

### Emergency Procedures

1. **Immediate Shutdown**: Set mode to `Winter`.
2. **Device Failure**: The system notifies and isolates dependent loads when pump state is known unsafe.
3. **Power Outage**: In **Normal**, HA re-applies mode on start and gates heater/ice maker behind pump confirmation. Use **Winter** or **Shutdown/Maintenance** during seasonal priming until the tank is ready.

### Shutdown/Maintenance Mode

1. **When to Use**: Replacing filters, UV lamp work, flushing lines manually, or other maintenance requiring pump pressure.
2. **What Happens**: Pump stays ON; heater, ice maker, UV, and auto-flush helpers stay OFF.
3. **Exit**: Set mode back to **Normal**, **Away**, or **Winter**.
## Future Enhancements

### Planned Features

- Flow rate monitoring for filter life optimization
- Advanced scheduling for away mode operations
- Integration with weather data for freeze protection
- Automated filter flush scheduling optimization

### Considerations for Expansion

- Addition of flow sensors for leak detection and filter life tracking
- Temperature monitoring for freeze protection
- Integration with home energy management
- Sprinkler system selective operation during watering mode

## Troubleshooting

### Common Issues

1. **UV Light Health Alarm**: Check power consumption, replace bulbs if <50W
2. **Device Offline**: Check network connectivity and device power
3. **Hot Water Tank Verification**: Ensure adequate fill time (5+ minutes)
4. **UV Protection Delay**: Normal 5-minute delay when changing modes

### Support Information

- ESPHome device logs available through Home Assistant
- Power consumption trends monitored for predictive maintenance
- Message history available in automation traces

## Important Notes

- **Filter Flushing**: Away UV-side flush is scheduled by HA and timed locally by the ESPHome flush button
- **Power Thresholds**: UV light >50W indicates healthy bulbs
- **Network Requirements**: Devices require stable 192.168.6.x connectivity
- **Manual Overrides**: Available on individual devices for emergency access
- **UV Protection**: Delayed mode switching reduces rapid UV cycling

## Warranty and Compliance

- UV Pure Cactus 9 system requires annual bulb replacement for warranty compliance
- ESPHome devices provide local control and monitoring
- All automations designed for UI compatibility and editing
- System meets residential water treatment safety standards

### Flush Controllers

The spin-filter controller and the cabin water-pressure monitor have been removed. The UV flush is handled by ESPHome using local interval and duration settings. Home Assistant enables or disables that flush helper and can trigger the manual flush button; it does not drive the valve relay directly.

### Big-Blue Filter Cartridges & Part Numbers

- **BB #1 Sediment**: 20″ × 4.5″ Pentair **DGD-7525-20** dual-gradient sediment filter (75→25 µm). Typical life: 2 summers (730 d). Helper: `input_datetime.bb1_sediment_changed`. Sensor: `sensor.bb1_sediment_life_remaining`.
- **BB #2 Polish**: 20″ × 4.5″ Pentair **DGD-5005-20** dual-gradient sediment filter (50→5 µm). Typical life: 2 summers. Helper: `input_datetime.bb2_polish_changed`. Sensor: `sensor.bb2_polish_life_remaining`.
- **BB #3 Carbon**: 20″ × 4.5″ Pentair Pentek **GAC-20BB** carbon cartridge. Typical life: 1 summer. Helper: `input_datetime.bb3_carbon_changed`. Sensor: `sensor.bb3_carbon_life_remaining`.
- **BB #4 Tannin**: 20″ × 4.5″ Max Water **20" × 4.5" Tannin Reduction Resin** cartridge. Typical life: 2 summers. Helper: `input_datetime.bb4_tannin_changed`. Sensor: `sensor.bb4_tannin_life_remaining`.

**Filter Life Tracking**: Time-based system using installation dates. Life remaining calculated as percentage of expected lifespan.

**Replacement Triggers**:

- Time-based: Days since installation
- Visual inspection: Manual override when filters appear dirty
- Water quality: If water quality sensors are added

Whenever you replace a cartridge, open the **Filter Life** card on the dashboard and update the *Last Changed* date. The corresponding *Life Remaining %* resets to 100 % and counts down automatically.

### Filter-Replacement Notifications

Filter life warnings (`filter_life_warning_normal_only.yaml`) trigger when any filter is below 10% life remaining for 24 hours in Normal mode only.

---

**Document Version**: 2.2
**Last Updated**: 2026-09-20
**System Version**: Home Assistant with ESPHome Integration
**Automation Compatibility**: UI Editor Compatible
**UV Protection**: delayed mode switching
**Mode-Based**: 4 operating modes with voice control
