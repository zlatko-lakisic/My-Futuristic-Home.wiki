# Services Frigate

## Purpose
Document Frigate application-level configuration used for object/audio detection and event delivery.

## Components / Files
- `services/frigate.md`
- `homeassistant/docs_ha/frigate_setup.md`
- `homeassistant/frigate_inventory.md`

## How It Works
- Frigate consumes RTSP streams via `go2rtc` restream paths.
- Detection pipeline uses hardware acceleration and external inference endpoint (`CodeProject.AI` style API configuration).
- Core outputs:
  - object and occupancy entities (including **zone** occupancy)
  - snapshots/clips
  - MQTT event stream for HA automations
- Named zones used by HA (Aug 2026):
  - `driveway` / `driveway_zone` — person + car alerts and driveway floods (detect **1280×720**; zone tightened Aug 2026 to cut road + parked pad; person/car `min_area` + score filters; top-road motion mask)
  - `front_door` / `near_front_door` — people-on-steps alerts and front-yard floods
- Zone AI + GIF notify path: [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI)

## Operational Notes
- Keep environment-variable based secrets in external env files.
- Tune `record`, `snapshots`, and camera-specific zones according to retention and alert quality needs.
- Maintain camera IDs consistently across Frigate config and HA automations (`front_door` = Front Yard camera).
- Face recognition and LPR are enabled; household Family Car / **KXS-9837** lives in Frigate `known_plates`. Zone AI notify titles take plates from `sensor.driveway_last_recognized_plate`, not LLM guesses.

## Troubleshooting
- Missing events in HA: verify MQTT broker credentials and topic flow.
- High GPU/CPU load: reduce tracked labels or optimize stream role assignment.
- Camera-specific issues: test local `go2rtc` paths and upstream RTSP source.
- Wrong notify camera: check blueprint `camera` / `frigate_camera` inputs vs inventory.
- Empty driveway notifies: check `driveway_zone` occupancy / filters / masks in Frigate first.

## Related
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
- Repo: [`services/frigate.md`](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/services/frigate.md), [`docs_ha/frigate_setup.md`](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/homeassistant/docs_ha/frigate_setup.md)
