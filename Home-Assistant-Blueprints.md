# Home Assistant Blueprints

## Purpose
Document reusable blueprints and how they are consumed by automations/scripts/templates.

## Components / Files
- `homeassistant/blueprints/automation/gate_open_llm_vision_people.yaml`
- `homeassistant/blueprints/automation/homeassistant/*`
- `homeassistant/blueprints/script/homeassistant/*`
- `homeassistant/blueprints/template/homeassistant/*`
- **HACS:** `blueprints/automation/zlatko-lakisic/smart_sequential_watering.yaml` from [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering)

## How It Works
- Custom and imported blueprints provide reusable trigger/action templates.
- Gate AI blueprint centralizes camera trigger, LLM analysis, notification composition, and people-based notify routing.
- Smart sequential watering blueprint wraps sun/manual triggers and passes zone catalogs + helpers into `script.ai_sequential_watering`.
- Automations reference blueprints using `use_blueprint` and provide instance-specific inputs (`homeassistant/includes/smart_watering_*`).

## Operational Notes
- Keep blueprint defaults aligned with active dashboard routes and script fields.
- Re-import/reload blueprints in HA after structural HACS updates.
- Prefer blueprint updates over copy-paste automation divergence.

## Troubleshooting
- Automation breaks after blueprint change: verify input keys and expected types.
- Notify targeting regressions: check `notify_people` resolution logic and person entities.
- Watering blueprint not visible: confirm HACS Agentic Watering install and path `zlatko-lakisic/smart_sequential_watering.yaml`.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
