# Home Assistant Device Inventories

## Purpose
Consolidate protocol and integration inventory pages for quick asset lookup.

## Components / Files
- `homeassistant/zigbee_inventory.md`
- `homeassistant/zwave_inventory.md`
- `homeassistant/nest_protect_inventory.md`
- `homeassistant/google_nest_inventory.md`
- `homeassistant/smartthings_inventory.md`
- `homeassistant/frigate_inventory.md`

## How It Works
- Inventories track device populations, models/manufacturers, and integration context.
- Zigbee inventory includes coordinator metadata and IEEE-level device IDs.
- Z-Wave inventory tracks manufacturer/model/version and mesh-supporting nodes.
- Frigate inventory maps camera IDs and area grouping for dashboard and automation references.

## Operational Notes
- Update inventories when adding/removing hardware, not only when automations change.
- Keep camera naming synchronized across Frigate config, HA entities, and dashboards.
- Use inventory updates as part of migration/change-management checklists.

## Troubleshooting
- Entity/device mismatch: compare inventory naming with live HA entity registry.
- Weak mesh behavior: verify placement of repeaters/routing-capable devices.
- Camera reference drift: audit Frigate camera IDs versus automation trigger entities.

## Related
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
