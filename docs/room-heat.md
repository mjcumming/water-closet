# Water closet room heat

The water closet at the cabin holds the water system: pump, tank heater, filters and UV light. Winter 2026-27 is a trial of keeping that room above freezing with one small heater, to find out whether it works and what it costs. Only liquids are stored there this year, so a freeze would cost little.

## How it works

- **Heater:** an Amazon Basics 500 W ceramic space heater, plugged into a Sonoff THR316D relay with a THS01 temperature and humidity sensor. The THR316D runs ESPHome. Its config lives on the cabin Home Assistant as `esphome/water-closet-heater.yaml`, with the shared cabin settings in `esphome/packages/common.yaml`; copies are under `cabin/` in the `home-assistant-config` repository.
- **Thermostat:** the relay runs its own thermostat, so the room stays heated when Home Assistant or the network is down. Home Assistant shows it as `climate.waterclosetheater_water_closet_heater`.
- **Target 10 °C:** chosen higher than freeze protection needs, to buy time during a power cut.
- **Heat swing:** `number.water_closet_water_closet_heater_heat_swing` sets how far the room drifts either side of the target. Heat starts below target minus the swing and stops at target plus the swing. It is ±1.5 °C, so 8.5–11.5 °C, and can be set from 0.2 to 3.0 °C on the device page (Configuration) or the relay's own web page at 192.168.4.46. The relay keeps the value through a restart. Each burn and each pause lasts at least 3 minutes.
- **Safety:** with no good temperature reading, the relay turns the heater off. After an hour without one it restarts itself.

A wider swing means fewer, longer burns. It doesn't change energy use: that is set by the room's average temperature against the outside.

## Measuring cost

`packages/water_closet_heat_trial.yaml` on the cabin Home Assistant (copy in `home-assistant-config` under `cabin/`), added 2026-12-14:

| Entity | What it shows |
|---|---|
| `sensor.water_closet_heater_power` | 500 W while the thermostat is heating, otherwise 0 |
| `sensor.water_closet_heater_energy` | kWh since 2026-12-14 |
| `sensor.water_closet_heater_energy_daily`, `_monthly` | kWh per day and per month |
| `sensor.cabin_outdoor_temperature` | met.no temperature for the cabin, kept in long-term statistics |

Power is estimated from heating time and the heater's rating, because the THR316D has no power metering. A ceramic heater draws somewhat less once hot, so the totals read a little high.

## Results so far

| Period | Swing | Outside | Starts per day | Heating time |
|---|---|---|---|---|
| 2026-12-13 | ±0.2 °C, 30 s minimums | about −8 °C | 86 | 30 % |
| 2026-12-14 overnight | ±0.5 °C, 3 min minimums | not logged | about 60 | 33 % |
| From 2026-12-14 11:30 | ±1.5 °C, 3 min minimums | | | |

From the first day, the room loses about 9 W per degree of difference from the outside. At a 10 °C target that is roughly:

| Outside | Heating time | Energy per day |
|---|---|---|
| −8 °C | about 32 % | about 3.8 kWh |
| −20 °C | about 52 % | about 6.3 kWh |
| −35 °C | about 78 % | about 9.4 kWh |

The heater would run flat out at around −45 °C outside. November to March comes to about 600–650 kWh using rough regional monthly averages, not measured cabin data. At an assumed 20¢/kWh all-in that is about $125; the actual electricity rate isn't recorded yet.

With the heater off, the room's air cooled about 1 °C every 16 minutes at −8 °C outside. At that rate the air reaches 0 °C about 4 hours into a power cut from 10 °C, or 3 hours from 7 °C. That is a floor: liquids, pipes and walls cool more slowly than the air.

## History

- **2026-12-13:** the heater held 9.7–10.6 °C over the previous two weeks, with no sensor errors. It switched 86 times a day.
- **2026-12-14:** swing widened to ±0.5 °C, then made adjustable and set to ±1.5 °C. The energy and outdoor temperature sensors were added. Two water heater automations that had been off since they were written, "Water Heater: Reconcile on Device Online" and "Reconcile on Pump On", were deleted.

## Open items

- **End-of-season review:** compare daily kWh with outdoor temperature, work out the season's cost at the real rate, and decide whether to heat the room next winter and what can be stored there.
- **OTA password:** ESPHome warns that the cabin devices' OTA password wastes flash and RAM and recommends an encryption key. It is in the shared `common.yaml`, so it affects every cabin device, and a mistake could leave one needing a USB reflash on site. Change it during a visit, on one device first.
- **Lower target:** 7 °C would save about 15 % at the cost of about an hour less in a power cut.
