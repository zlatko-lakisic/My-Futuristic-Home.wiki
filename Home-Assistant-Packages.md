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
- `homeassistant/packages/ai_dusk_sequential_watering_script.yaml` — script entity `script.ai_dusk_sequential_watering`
- `homeassistant/packages/rest_command_ai_watering.yaml` — OpenWeatherMap, Open-Meteo, Recorder history, Ollama chat; helper-backed HA API token header

## How It Works
- Packages are loaded through `configuration.yaml` package include mapping.
- Some package entities rely on companion scripts (for example Python transform scripts for top-process extraction).
- Package entities drive dashboard cards and automation conditions.

## Operational Notes
- Deploy both YAML and required companion script files together.
- For command-line backed package sensors, verify host dependencies and executable paths.
- Maintain naming consistency to avoid broken dashboard entity references.

## Troubleshooting
- Entity missing after deploy: check package include name and file location.
- Package loads but no data: validate upstream endpoint and command/script execution.
- Dashboard card shows unavailable: confirm entity IDs still match package outputs.

## Related
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Troubleshooting](Home-Assistant-Troubleshooting)
