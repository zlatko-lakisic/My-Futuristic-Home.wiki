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
  - object and occupancy entities
  - snapshots/clips
  - MQTT event stream for HA automations

## Operational Notes
- Keep environment-variable based secrets in external env files.
- Tune `record`, `snapshots`, and camera-specific zones according to retention and alert quality needs.
- Maintain camera IDs consistently across Frigate config and HA automations.

## Troubleshooting
- Missing events in HA: verify MQTT broker credentials and topic flow.
- High GPU/CPU load: reduce tracked labels or optimize stream role assignment.
- Camera-specific issues: test local `go2rtc` paths and upstream RTSP source.

## Related
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
