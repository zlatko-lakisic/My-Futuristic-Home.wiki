# Home Assistant Automations

## Purpose
Document automation organization and high-impact automation domains.

## Components / Files
- `homeassistant/automations.yaml`
- `homeassistant/automations/01_core_automations.yaml`
- `homeassistant/automations/02_ai_and_notifications.yaml`
- `homeassistant/automations/03_operations_and_presence.yaml`
- `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml` — sunset trigger → `script.ai_dusk_sequential_watering` (see [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering))
- `homeassistant/automations/04_living_room_climate_exclusivity.yaml`

## How It Works
- Automations are split by domain and merged with `!include_dir_merge_list`.
- AI notification flows reference Frigate/LLM routines and mobile notify targeting.
- Gate automations use blueprint-driven logic with `notify_people` fan-out behavior.
- Climate exclusivity rules prevent conflicting heat/cool state transitions.

## Operational Notes
- Keep click paths and dashboard slugs aligned with Lovelace dashboard IDs.
- Prefer blueprint-backed automations for repeatable gate/camera patterns.
- When updating trigger entities, verify corresponding scripts/notifications are still valid.

## Troubleshooting
- Trigger fires but no push: verify people mapping and mobile notify service names.
- Wrong page opens from notification: confirm current dashboard route (for example `/backyard-yaml/...`).
- Duplicate/contradictory climate actions: review exclusivity automation ordering and script mode.

## Related
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Blueprints](Home-Assistant-Blueprints)
- [Services Frigate](Services-Frigate)
