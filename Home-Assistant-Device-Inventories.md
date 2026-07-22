# Home Assistant Device Inventories

## Purpose

Index of protocol and integration inventory pages. Detailed narrative docs under Device Networks (The Senses) own the Z-Wave, Zigbee, perimeter gate, and NFC/lock writeups. Compact markdown tables remain in the main repo for quick diffs.

## Device Networks (The Senses)

| Topic | Wiki | Repo source |
| :--- | :--- | :--- |
| Z-Wave mesh | [Home Assistant Z-Wave Network](Home-Assistant-Z-Wave-Network) | `homeassistant/docs_ha/zwave_network.md` |
| Zigbee lighting / presence | [Home Assistant Zigbee Lighting and Sensors](Home-Assistant-Zigbee-Lighting-and-Sensors) | `homeassistant/docs_ha/zigbee_lighting_sensors.md` |
| Perimeter gates (YoLink / LoRa-family) | [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter) | `homeassistant/docs_ha/lorawan_perimeter.md` |
| NFC entry + Yale locks | [Home Assistant NFC Entry](Home-Assistant-NFC-Entry) | `homeassistant/docs_ha/nfc_entry.md` |

## Compact inventory tables (repo)

- `homeassistant/zwave_inventory.md`
- `homeassistant/zigbee_inventory.md`
- `homeassistant/nest_protect_inventory.md`
- `homeassistant/google_nest_inventory.md`
- `homeassistant/smartthings_inventory.md`
- `homeassistant/frigate_inventory.md`

## How It Works

- Prefer the Device Networks wiki pages for architecture, automations, and troubleshooting.
- Keep compact inventory tables updated when adding or removing hardware.
- Frigate camera naming must stay aligned across Frigate config, HA entities, and dashboards.

## Operational Notes

- Update inventories when hardware changes, not only when automations change.
- Weak mesh behavior: verify Z-Wave extenders and Zigbee TRADFRI routers before replacing battery endpoints.
- Perimeter gate AI alerts depend on YoLink contact state plus LLM Vision and Frigate cameras.

## Troubleshooting

- Entity/device mismatch: compare inventory naming with the live HA device registry.
- Camera reference drift: audit Frigate camera IDs versus automation trigger entities.
- Entry issues: see [Home Assistant NFC Entry](Home-Assistant-NFC-Entry). Do not publish unlock rules in this wiki.

## Related

- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
- [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter)

---

## License
This project is licensed under the MIT License.  
See: [LICENSE](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/LICENSE)

## Attribution
- Copyright (c) 2026 `zlatko-lakisic`
- Repository and documentation attribution: My Futuristic Home project by Zlatko Lakisic.

## Professional Profile
- LinkedIn: [https://www.linkedin.com/in/zlatko-lakisic/](https://www.linkedin.com/in/zlatko-lakisic/)

## Quick Navigation
[Home](Home) · [Home Assistant](Home-Assistant-Architecture) · [Infrastructure](Infrastructure-Networking) · [Services](Services-Traefik) · [Storage](Storage-NAS1)
