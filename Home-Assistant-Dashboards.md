# Home Assistant Dashboards

## Purpose
Document Lovelace dashboard structure and route conventions.

## Components / Files
- `homeassistant/dashboards/infrastructure.yaml`
- `homeassistant/dashboards/home_control.yaml`
- `homeassistant/dashboards/backyard.yaml`
- `homeassistant/dashboards/torrents.yaml`
- `homeassistant/configuration.yaml` (`lovelace.dashboards`)

### Backyard irrigation & soil moisture

`backyard.yaml` includes **BHyve zone tiles** (must use current **`valve.*`** entity IDs) and a **SOIL MOISTURE** card (`custom:statistics-graph-chart-card`, `chart_mode: ranking`). Ranking charts draw on a canvas; contrast fixes use explicit axis/state colors and **`card_mod`** CSS variables when theme text is illegible on dark cards.

See [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering) for concepts and troubleshooting.

## How It Works
- Dashboards are YAML-mode pages registered under custom Lovelace dashboard keys.
- Navigation paths and notification click paths must reference the active dashboard key.
- Backyard dashboard routes currently use the `backyard-yaml` path segment.

## Operational Notes
- When renaming dashboard keys, update:
  - `configuration.yaml` dashboard mapping
  - dashboard internal `navigation_path` and `back_path`
  - automations/blueprints `notification_click_path`
- Keep dashboards focused on operational actions and health signals.

## Troubleshooting
- Notification opens wrong/404 page: route slug mismatch between automation and dashboard.
- Card/resource issues: verify `www/` assets and custom card availability on HA host.
- Page not visible: confirm dashboard registration and permissions in `configuration.yaml`.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
