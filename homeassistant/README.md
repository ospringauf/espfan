
# Home Assistant (temperature control)

This folder contains YAML snippets and notes for a Home Assistant setup that controls radiator TRVs via a virtual thermostat, and keeps a wall thermostat UI in sync.

## Files in this folder

- `sync_thermostats_setpoint.yaml`: Sync setpoints between a user-facing thermostat (BEOK) and the virtual thermostat.
- `beok_align_currenttemp.yaml`: Align BEOK's displayed temperature with a reference sensor.
- `sync_outdoor_temp.yaml`: Optional helper(s) to mirror an outdoor temperature sensor into HA entities.
- `input_booleans.yaml`, `input_numbers.yaml`: Helper entities used by the automations.

## Hardware / integrations (overview)

- Home Assistant
- Zigbee2MQTT (TRVs + sensors)
- ESPHome integration (fan controller(s))
- Versatile Thermostat integration (VTherm1): https://github.com/jmcollin78/versatile_thermostat

## Entity mapping (example)

Entity IDs are instance-specific; these are the names used in one HA installation:

- `climate.vtherm1`: Virtual thermostat (VTherm1) controlling TRV setpoints
- `climate.beok_thermostat`: BEOK thermostat (used as UI only)
- `climate.TRVZB_vorne` and `climate.TRVZB_hinten`: Sonoff TRVZB radiator valves (controlled by VTherm1)
- `sensor.desk_temperature`: Indoor reference temperature sensor (SZ-T04)
- `input_boolean.guard_sync_thermostats`: Guard boolean preventing sync loops

## Control logic summary

- VTherm1 (`climate.vtherm1`) is the “master” controlling TRV setpoints.
- The BEOK device (`climate.beok_thermostat`) is used for user interactions (display + setpoint changes).
- Automations sync the setpoint both ways (with a guard to avoid loops).
- The indoor reference sensor is `sensor.desk_temperature`.
- The ESPHome temperature sensor on the fan controller is not used for thermostat control (fan control only).

## VTherm1 configuration (overview)

- Type: `over_climate`
- Underlying devices: `climate.TRVZB_vorne`, `climate.TRVZB_hinten`
- Reference sensor: `sensor.desk_temperature`
- Entity name: `climate.vtherm1`
- Setpoint sync: automations in `sync_thermostats_setpoint.yaml` between `climate.vtherm1` and `climate.beok_thermostat`
- Notes:
	- Physical TRV dial changes are followed by VTherm via “follow underlying”.
	- VTherm regulates TRV setpoints; TRVs are not fed an external temperature directly via Zigbee2MQTT.
	- Time filtering and similar VTherm features are configured in the HA UI, not tracked in this repo.

## Zigbee devices (references)

- Sonoff TRVZB
	- https://help.sonoff.tech/docs/trvzb
	- https://www.zigbee2mqtt.io/devices/TRVZB.html

- BEOK BOT-R15W
	- https://de.beok-controls.com/room-thermostat/gas-boiler-heating-thermostat/wired-gas-boiler-thermostats-bot-r15w-zigbee.html
	- https://de.beok-controls.com/uploads/34945/files/BOT-R15W-ZIGBEE-Gas-Boiler-Thermostat-Manual.pdf
	- https://www.zigbee2mqtt.io/devices/BOT-R15W.html

- SZ-T04 desk sensor
	- https://www.zigbee2mqtt.io/devices/SZ-T04.html

- ZTH11 outdoor temperature/humidity sensor (IP65, no display)
	- Identified in Z2M as Tuya `TS0601_temperature_humidity_sensor_2`:
		https://www.zigbee2mqtt.io/devices/TS0601_temperature_humidity_sensor_2.html
	- https://manuals.plus/ae/1005009682066497

- WSD500A indoor temperature/humidity sensor (no display)
	- https://www.zigbee2mqtt.io/devices/WSD500A.html#tuya-wsd500a
	- manual: https://ae01.alicdn.com/kf/Seeb674fd88e743d092611304d4d7b03ao.pdf

## Fan controller notes

Fan controller wiring/pins and ESPHome entities are documented in the device folders:

- `fancontrol-2/README.md`
- `fancontrol/README_fancontrol_c3.md`

