# Home Assistant Dashboards

## Purpose
Document Lovelace dashboard structure and route conventions.

## Components / Files
- `homeassistant/dashboards/infrastructure.yaml`
- `homeassistant/dashboards/home_control.yaml`
- `homeassistant/dashboards/backyard.yaml`
- `homeassistant/dashboards/torrents.yaml`
- `homeassistant/configuration.yaml` (`lovelace.dashboards`)

### Infrastructure (`infrastructure.yaml`)

- **Physical servers & NVR cluster:** The HA host / Proxmox / Glances helper hosts use a **vertical-stack** so the “Home Assistant & VMs” subtitle and full-width **Glances** cards (including **Jetson Orin**, `sensor.omega_jetson_orin_*`) stack in one column.
- **NVR vs GPU column:** The NVR block and **GPU MONITORING (NVIDIA)** column sit in a **`custom:layout-card`** grid. At **`max-width: 1100px`**, the grid uses a single column so the **GPU stack wraps under the NVR** stack on small screens.

### Backyard irrigation & soil moisture

`backyard.yaml` includes **BHyve zone tiles** and a **SOIL MOISTURE** card (`custom:statistics-graph-chart-card`, `chart_mode: ranking`). Prefer **`valve.*`** zone entities where the integration exposes them; **Orbit sometimes exposes a zone as `switch.*` only** (e.g. **Top Flowers**, **Zone 4** on the flower-garden timer)—those tiles must use the **switch** entity or Lovelace shows **Entity not found**. Reconcile tiles with **Developer tools → States** or `.storage/core.entity_registry` after any BHyve rename.

**IRRIGATION ZONES → FLOWER BEDS & LAWN** uses **seven** tiles (east lawn, east flower bed, top flowers, back lawn, slope kitchen left, front yard, zone 4). The vegetable row uses three **`valve.vegitable_garden_timer_*`** zones (third slot: **zucchini & eggplant**, not the removed `*_top_zone_zone` valve ID).

Ranking charts draw on a canvas; contrast fixes use explicit axis/state colors and **`card_mod`** CSS variables when theme text is illegible on dark cards.

See [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering) for HACS Agentic Watering, Jetson LLM endpoint, entity table, and troubleshooting. Jetson Glances cards are separate from orchestrator health — see [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration).

### Recent updates (2026-07)

- Irrigation docs aligned to HACS **Agentic Watering** + Jetson `ai-orchestrator` (not the old monolithic `ai_dusk_*` packages).
- Infrastructure: Jetson Glances card; responsive NVR/GPU column; HA/VM column layout.
- Backyard: BHyve entity IDs corrected; **`\\192.168.89.25\config`** and `homeassistant/` must stay in sync via [Operations Runbook](Operations-Runbook) **Push** after editing dashboards in Git, or **Pull** after editing on the HA host.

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
