# Home Assistant Scripts and Templates

## Purpose
Document script/template patterns that drive AI notifications, climate control, irrigation, and helper entities.

## Components / Files
- `homeassistant/scripts.yaml`
- `homeassistant/templates.yaml`
- `homeassistant/mqtt.yaml`

BHyve helpers (`bhyve_start_selected_zone`, `bhyve_stop_selected_zone`, `bhyve_toggle_selected_zone`) call **`bhyve.start_watering`** / **`stop_watering`** with **`minutes | int`**.

**Agentic watering pipeline:** `script.ai_sequential_watering` ships in the HACS package `custom_components/agentic_watering/packages/smart_sequential_watering_script.yaml`. Site dry-run helper: `script.ai_watering_simulate_test` in `packages/smart_sequential_watering_instance.yaml`. See [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering).

## How It Works
- `process_ai_analysis_and_notification` orchestrates:
  - stream analysis via `llmvision.stream_analyzer`
  - response text cleanup/normalization
  - people-based mobile service resolution
  - notification fan-out with fallback
- `control_climate` provides entity-driven climate state transitions with off/cool/heat branches.
- Template entities unify sensor state and expose normalized entities for dashboards/automations.
- Irrigation script uses REST commands from the same HACS package (OWM, Open-Meteo, history, chat completions).

## Operational Notes
- Keep script field names stable for blueprint and automation compatibility.
- Use template sensors to abstract raw integration differences.
- Validate notification title/body formatting after any AI prompt/response changes.
- Legacy `script.ai_dusk_sequential_watering` may remain unavailable after HACS migration.

## Troubleshooting
- Script runs but no notification: inspect generated notify service list and fallback branch.
- Template entity missing: verify include wiring and template syntax.
- Climate mode mismatch: confirm underlying entity IDs still match current integrations.
- Watering LLM timeout: Jetson / Traefik path — [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration).

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Packages](Home-Assistant-Packages)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- Plugin: https://github.com/zlatko-lakisic/hacs-agentic-watering
