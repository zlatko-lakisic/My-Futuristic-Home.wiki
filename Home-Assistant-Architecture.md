# Home Assistant Architecture

## Purpose
Document how Home Assistant configuration is composed and loaded in this project.

## Components / Files
- `homeassistant/README.md`
- `homeassistant/configuration.yaml`
- `homeassistant/templates.yaml`
- `homeassistant/mqtt.yaml`

## How It Works
- Main includes in `configuration.yaml`:
  - `automation: !include_dir_merge_list automations/`
  - `script: !include scripts.yaml`
  - `scene: !include scenes.yaml`
  - `template: !include templates.yaml`
  - `mqtt: !include mqtt.yaml`
- Lovelace dashboards are registered under `lovelace:` and loaded from `homeassistant/dashboards/`.
- Reusable package blocks are pulled from `homeassistant/packages/`.

## Operational Notes
- Keep include structure stable to avoid runtime entity churn and config load errors.
- Track package-level dependencies (custom sensors/scripts) when moving files.
- Do not commit host-specific secret payloads.

## Troubleshooting
- Configuration fails to load: inspect include target existence and YAML syntax.
- Missing entities: confirm package include naming and reload sequence.
- Cloud integration errors: verify host-only credential files are present on live system.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
- [Operations Runbook](Operations-Runbook)
