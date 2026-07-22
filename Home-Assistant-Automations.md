# Home Assistant Automations

## Purpose
Document automation organization and high-impact automation domains.

## Components / Files
- `homeassistant/automations.yaml`
- `homeassistant/automations/01_core_automations.yaml`
- `homeassistant/automations/02_ai_and_notifications.yaml`
- `homeassistant/automations/03_operations_and_presence.yaml`
- `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml` — HACS blueprint dusk → `script.ai_sequential_watering`
- `homeassistant/automations/03b_ai_lawns_dawn_watering.yaml` — HACS blueprint dawn lawns (seasonal)
- `homeassistant/automations/04_living_room_climate_exclusivity.yaml`
- Instance package also defines `ai_sequential_watering_resume_after_restart`

## How It Works
- Automations are split by domain and merged with `!include_dir_merge_list`.
- Irrigation dusk/dawn use blueprint `zlatko-lakisic/smart_sequential_watering.yaml` with inputs from `homeassistant/includes/` — see [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering).
- AI notification flows reference Frigate/LLM routines and mobile notify targeting.
- Climate exclusivity rules prevent conflicting heat/cool state transitions.

## Operational Notes
- Keep click paths and dashboard slugs aligned with Lovelace dashboard IDs.
- Prefer blueprint-backed automations for repeatable gate/camera and watering patterns.
- Legacy `automation.ai_dusk_*` / `bhyve_ai_dusk_*` entities may appear unavailable after the HACS cutover — use `automation.ai_sequential_watering*`.

## Troubleshooting
- Trigger fires but no push: verify people mapping and mobile notify service names.
- Wrong page opens from notification: confirm current dashboard route (for example `/backyard-yaml/...`).
- Watering LLM errors: check Jetson / `ai-orchestrator` — [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration).

## Related
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Blueprints](Home-Assistant-Blueprints)
- [Services Frigate](Services-Frigate)
