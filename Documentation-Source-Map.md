# Documentation Source Map

## Purpose
This page defines which repository files are the source of truth for each wiki page.

## Wiki-only assets
Images committed only to **this wiki repo** (not the main `My-Futuristic-Home` repo) live under **`assets/`**. Examples on [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering): `assets/smart_garden_banner.png` (page header), `assets/smart_garden_flow.png` (pipeline diagram under *High-level architecture*).

## External repos (not in My-Futuristic-Home tree)
| Wiki / topic | Canonical repo |
|--------------|----------------|
| Agentic Watering HACS plugin | https://github.com/zlatko-lakisic/hacs-agentic-watering |
| Agentic Orchestration / Jetson | https://github.com/zlatko-lakisic/agentic-orchestration |
| MSNSwitch HACS | https://github.com/zlatko-lakisic/hacs-msnswitch |
| Traefik / Warpgate / ai-orchestrator route | https://git.omega-it.solutions/omegait/docker-infrastructure.git |

## Source-To-Page Ownership
- `README.md` -> `Project-Overview`, `Repository-Structure`
- `LICENSE` -> `_Footer`
- `infrastructure/networking.md`, `infrastructure/networks.md`, `infrastructure/mikrotik_config.md`, `infrastructure/mikrotik_mostar_config.md`, `infrastructure/mikrotik_roaming_config.md`, `infrastructure/mikrotik_mostar_public_wan_ip.rsc` -> `Infrastructure-Networking`
- `infrastructure/hardware.md` -> `Infrastructure-Hardware`
- `infrastructure/proxmox.md` -> `Infrastructure-Proxmox`
- `infrastructure/nvr.md`, `infrastructure/cameras.md` -> `Infrastructure-NVR-and-Cameras`
- `infrastructure/messaging.md` -> `Infrastructure-Messaging`
- `infrastructure/switching.md`, `infrastructure/msn_switches.md` -> `Infrastructure-Switching`
- `infrastructure/jetson_agentic_orchestration.md` -> [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration)
- `services/traefik.md` -> `Services-Traefik` (ai-orchestrator detail also in docker-infrastructure)
- `services/unifi.md` -> `Services-UniFi`
- `services/frigate.md` -> `Services-Frigate`
- `services/mdns_repeater.md` -> `Services-mDNS-Repeater`
- `storage/nas1.md` -> `Storage-NAS1`
- `storage/nas2.md` -> `Storage-NAS2`
- `homeassistant/README.md`, `homeassistant/configuration.yaml` -> `Home-Assistant-Architecture`
- `homeassistant/automations.yaml`, `homeassistant/automations/*.yaml`, `homeassistant/docs_ha/automations_catalog.md` -> [Home Assistant Automations](Home-Assistant-Automations)
- `homeassistant/scripts.yaml`, `homeassistant/templates.yaml`, `homeassistant/scripts/*.yaml`, `homeassistant/docs_ha/scripts_catalog.md` -> [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- `homeassistant/dashboards/*.yaml`, `homeassistant/configuration.yaml` (`lovelace`) -> `Home-Assistant-Dashboards`
- `homeassistant/blueprints/**` + HACS blueprint under `custom_components/agentic_watering` / HA `blueprints/automation/zlatko-lakisic/` -> `Home-Assistant-Blueprints`
- `homeassistant/packages/**`, `homeassistant/includes/smart_watering_*.yaml`, `homeassistant/docs_ha/garden_agentic_watering.md` -> `Home-Assistant-Packages`, [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- `homeassistant/zigbee_inventory.md`, `homeassistant/zwave_inventory.md`, `homeassistant/nest_protect_inventory.md`, `homeassistant/google_nest_inventory.md`, `homeassistant/smartthings_inventory.md`, `homeassistant/frigate_inventory.md` -> `Home-Assistant-Device-Inventories`
- `homeassistant/docs_ha/zwave_network.md` -> [Home Assistant Z-Wave Network](Home-Assistant-Z-Wave-Network)
- `homeassistant/docs_ha/zigbee_lighting_sensors.md` -> [Home Assistant Zigbee Lighting and Sensors](Home-Assistant-Zigbee-Lighting-and-Sensors)
- `homeassistant/docs_ha/lorawan_perimeter.md` -> [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter)
- `homeassistant/docs_ha/zone_activity_ai.md` -> [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI)
- `homeassistant/docs_ha/nfc_entry.md` -> [Home Assistant NFC Entry](Home-Assistant-NFC-Entry)
- `homeassistant/docs_ha/integrations_catalog.md` -> [Home Assistant Integrations Catalog](Home-Assistant-Integrations-Catalog)
- `homeassistant/docs_ha/unified_climate_control.md` -> [Home Assistant Unified Climate Control](Home-Assistant-Unified-Climate-Control)
- `homeassistant/docs_ha/hacs_plugins.md` -> [Home Assistant HACS Plugins](Home-Assistant-HACS-Plugins)
- `homeassistant/docs_ha/radio_topology.md`, `homeassistant/docs_ha/frigate_setup.md`, `homeassistant/README.md` -> `Home-Assistant-Troubleshooting`
- `scripts/sync_homeassistant_config.ps1` -> `Operations-Runbook`
- `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml`, `03b_ai_lawns_dawn_watering.yaml`, `homeassistant/dashboards/backyard.yaml` -> [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)

## Not-Yet-Documented Areas
- `services/codeproject-ai.md` is linked in `README.md` but not present in the repo.
- Root `README.md` quick link points to `infrastructure/unifi.md`; active file is `services/unifi.md`.
