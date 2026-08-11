# Home Assistant Blueprints

## Purpose
Document reusable blueprints and how they are consumed by automations/scripts/templates.

## Components / Files
- `homeassistant/blueprints/automation/gate_open_llm_vision_people.yaml`
- `homeassistant/blueprints/automation/zone_activity_llm_vision.yaml`
- `homeassistant/blueprints/automation/homeassistant/*`
- `homeassistant/blueprints/script/homeassistant/*`
- `homeassistant/blueprints/template/homeassistant/*`
- **HACS:** `blueprints/automation/zlatko-lakisic/smart_sequential_watering.yaml` from [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering)

## How It Works
- Custom and imported blueprints provide reusable trigger/action templates.
- Gate AI blueprint centralizes gate-open trigger, LLM analysis, notification composition, and PEOPLE/DOG notify routing (FALLBACK still notifies with GIF when vision junk). Dogs are not labeled as people.
- Zone Activity AI blueprint turns Frigate zone occupancy (driveway person/car, front-door people) into a coalesced GIF + factual LLM notify; car-first capture starts immediately and waits for Frigate LPR before the description (Family Car vs unknown plate).
- Smart sequential watering blueprint wraps sun/manual triggers and passes zone catalogs + helpers into `script.ai_sequential_watering`.
- Automations reference blueprints using `use_blueprint` and provide instance-specific inputs (`homeassistant/includes/smart_watering_*`).

## Operational Notes
- Keep blueprint defaults aligned with active dashboard routes and script fields.
- Re-import/reload blueprints in HA after structural HACS updates.
- Prefer blueprint updates over copy-paste automation divergence.
- After zone AI prompt/temperature changes, reload automations so live instances pick up the blueprint.

## Troubleshooting
- Automation breaks after blueprint change: verify input keys and expected types.
- Notify targeting regressions: check `notify_service` / person devices.
- Zone AI bland or missing spicy text: LLM may be marked unusable (anti-hallucination) → Frigate latch fallback.
- Watering blueprint not visible: confirm HACS Agentic Watering install and path `zlatko-lakisic/smart_sequential_watering.yaml`.

## Related
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter)
