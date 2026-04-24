# Home Assistant Blueprints

## Purpose
Document reusable blueprints and how they are consumed by automations/scripts/templates.

## Components / Files
- `homeassistant/blueprints/automation/gate_open_llm_vision_people.yaml`
- `homeassistant/blueprints/automation/homeassistant/*`
- `homeassistant/blueprints/script/homeassistant/*`
- `homeassistant/blueprints/template/homeassistant/*`

## How It Works
- Custom and imported blueprints provide reusable trigger/action templates.
- Gate AI blueprint centralizes camera trigger, LLM analysis, notification composition, and people-based notify routing.
- Automations reference blueprints using `use_blueprint` and provide instance-specific inputs.

## Operational Notes
- Keep blueprint defaults aligned with active dashboard routes and script fields.
- Re-import/reload blueprints in HA after structural updates.
- Prefer blueprint updates over copy-paste automation divergence.

## Troubleshooting
- Automation breaks after blueprint change: verify input keys and expected types.
- Notify targeting regressions: check `notify_people` resolution logic and person entities.
- Blueprint not visible in UI: confirm file path under `homeassistant/blueprints/`.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
