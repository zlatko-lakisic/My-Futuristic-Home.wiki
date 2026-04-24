# Home Assistant Scripts and Templates

## Purpose
Document script/template patterns that drive AI notifications, climate control, and helper entities.

## Components / Files
- `homeassistant/scripts.yaml`
- `homeassistant/templates.yaml`
- `homeassistant/mqtt.yaml`

## How It Works
- `process_ai_analysis_and_notification` orchestrates:
  - stream analysis via `llmvision.stream_analyzer`
  - response text cleanup/normalization
  - people-based mobile service resolution
  - notification fan-out with fallback
- `control_climate` provides entity-driven climate state transitions with off/cool/heat branches.
- Template entities unify sensor state and expose normalized entities for dashboards/automations.

## Operational Notes
- Keep script field names stable for blueprint and automation compatibility.
- Use template sensors to abstract raw integration differences.
- Validate notification title/body formatting after any AI prompt/response changes.

## Troubleshooting
- Script runs but no notification: inspect generated notify service list and fallback branch.
- Template entity missing: verify include wiring and template syntax.
- Climate mode mismatch: confirm underlying entity IDs still match current integrations.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Packages](Home-Assistant-Packages)
