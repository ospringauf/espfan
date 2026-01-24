# ESPHome + Home Assistant configs

This repo is a small collection of ESPHome device configs (fan controller(s), power meter experiments) plus Home Assistant YAML snippets for temperature control.

## What’s where

- Fan controller (current): `fancontrol-2/`
  - ESP32-S2 Mini based fan controller (PWM + power switch + DHT22 + RPM).
  - Start here: `fancontrol-2/README.md`
- Fan controller (older variant): `fancontrol/`
  - ESP32-C3 based version.
  - Docs: `fancontrol/README_fancontrol_c3.md`
- Power meter experiments: `ferraris/`
  - ESPHome configs/templates for a (Ferraris) electricity meter / ADC experiments.
- Home Assistant: `homeassistant/`
  - YAML snippets + entity naming conventions + Zigbee device notes.
  - Docs: `homeassistant/README.md`

## Quick start (ESPHome)

Pick a device folder, copy/edit its `secrets.yaml`, then run:

```bash
esphome run fancontrol-2/espfan-s2.yaml
```

See the device-specific README for wiring, pins, and substitutions.


