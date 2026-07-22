# Home Assistant Packages

## Purpose
Document package-based config modules and deployment caveats.

## Components / Files
- `homeassistant/packages/nvr_top_processes.yaml`
- `homeassistant/packages/nvr_glances_top_processes.py`
- `homeassistant/packages/nvr_glances_ip.py`
- `homeassistant/packages/qbittorrent_speed_k.yaml`
- `homeassistant/packages/axis_frigate_gauge_sensors.yaml`
- `homeassistant/packages/bhyve_manual_zone_resolve.yaml`
- `homeassistant/packages/smart_sequential_watering_instance.yaml` — site helpers, MQTT snapshot, resume automation, simulate script
- `homeassistant/packages/irrigation_zone_runtime_7d.yaml` — daily valve open-time history_stats
- **HACS (not in Git packages/):** `custom_components/agentic_watering/packages/rest_command_ai_watering.yaml`, `smart_sequential_watering_script.yaml` — included from `configuration.yaml`

## How It Works
- Packages are loaded through `configuration.yaml` package include mapping.
- Agentic watering splits **generic** YAML (HACS) from **site** YAML (this repo). See [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering).
- Some package entities rely on companion scripts (for example Python transform scripts for top-process extraction).

## Operational Notes
- Deploy both YAML and required companion script files together.
- After HACS Agentic Watering updates, restart HA once; site instance package paths stay the same.
- For command-line backed package sensors, verify host dependencies and executable paths.

## Troubleshooting
- Entity missing after deploy: check package include name and file location.
- Watering script missing: confirm HACS install and `!include custom_components/agentic_watering/packages/...` lines.
- Dashboard card shows unavailable: confirm entity IDs still match package outputs.

## Related
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Troubleshooting](Home-Assistant-Troubleshooting)
- Plugin: https://github.com/zlatko-lakisic/hacs-agentic-watering
