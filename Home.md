# My Futuristic Home Wiki

![My Futuristic Home Banner](https://raw.githubusercontent.com/zlatko-lakisic/My-Futuristic-Home/main/assets/banner.png)

This wiki is the operational and architectural reference for the full `My-Futuristic-Home` project.

## Start Here
- [Project Overview](Project-Overview)
- [Repository Structure](Repository-Structure)
- [Operations Runbook](Operations-Runbook)
- [Documentation Source Map](Documentation-Source-Map)

## Related GitHub / Git repos
| Repo | URL |
|------|-----|
| My-Futuristic-Home | https://github.com/zlatko-lakisic/My-Futuristic-Home |
| Agentic Orchestration (Jetson) | https://github.com/zlatko-lakisic/agentic-orchestration |
| Agentic Watering (HACS) | https://github.com/zlatko-lakisic/hacs-agentic-watering |
| MSNSwitch (HACS) | https://github.com/zlatko-lakisic/hacs-msnswitch |
| Docker / Traefik stacks | https://git.omega-it.solutions/omegait/docker-infrastructure.git |

## Recent documentation updates (2026-10)

- [Infrastructure Networking](Infrastructure-Networking): travel router `Kuca-Roaming` (`192.168.86.0/24`, L2TP `172.16.91.25`), dual WAN, automatic channel follow, open hotel Wi-Fi, and the captive-portal limitation.
- [Infrastructure Hardware](Infrastructure-Hardware): `Kuca-Roaming` recorded as a roaming device, outside the 9U rack.

## Recent documentation updates (2026-08)

- [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI): Frigate `driveway_zone` / `near_front_door` → GIF + Comstar Vision notifies (vehicle details, anti-hallucination, occupancy latch).
- [Home Assistant Automations](Home-Assistant-Automations): catalog refresh for zone AI, flood lights, removed legacy gate notify YAML.
- [Home Assistant Blueprints](Home-Assistant-Blueprints): `zone_activity_llm_vision` + gate FALLBACK behavior.
- [Services Frigate](Services-Frigate): zone names `driveway_zone` / `near_front_door`; Front Yard = `front_door`.
- [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter): east gate entity rename; legacy gate notifications removed.
- [Home Assistant Z-Wave Network](Home-Assistant-Z-Wave-Network): driveway / front-yard / west-gate flood lighting.

## Earlier documentation updates (2026-07)

- [Home Assistant Z-Wave Network](Home-Assistant-Z-Wave-Network): live Z-Wave JS mesh inventory and mesh notes.
- [Home Assistant Zigbee Lighting and Sensors](Home-Assistant-Zigbee-Lighting-and-Sensors): ZHA / SONOFF coordinator, IKEA lighting, Aqara presence.
- [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter): YoLink gate contacts and gate-open to AI camera summary workflow.
- [Home Assistant NFC Entry](Home-Assistant-NFC-Entry): Yale/August locks and NFC tap-to-enter architecture (no operational secrets).
- [Home Assistant Integrations Catalog](Home-Assistant-Integrations-Catalog): live map of every HA integration domain and what it is used for.
- [Home Assistant Unified Climate Control](Home-Assistant-Unified-Climate-Control): Nest heat + Midea AC behind one living-room thermostat.
- [Home Assistant Automations](Home-Assistant-Automations): full live automation catalog by architecture role.
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates): scripts catalog with sources and callers.
- [Home Assistant HACS Plugins](Home-Assistant-HACS-Plugins): installed HACS integrations and Lovelace plugins.
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering): rewritten for **HACS Agentic Watering** + Jetson LLM endpoint (replaces obsolete monolithic `ai_dusk_*` package docs).
- [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration): live k3s / Ollama / Traefik ingress for `ai-orchestrator.mostardesigns.com`.
- Repo mirrors under `homeassistant/docs_ha/` for Device Networks, integrations, climate, automations, scripts, and HACS.

## Infrastructure
- [Infrastructure Networking](Infrastructure-Networking)
- [Infrastructure Hardware](Infrastructure-Hardware)
- [Infrastructure Proxmox](Infrastructure-Proxmox)
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
- [Infrastructure Messaging](Infrastructure-Messaging)
- [Infrastructure Switching](Infrastructure-Switching)
- [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration)
- [Infrastructure LoRaWAN Perimeter](Infrastructure-LoRaWAN-Perimeter)

## Services
- [Services Traefik](Services-Traefik)
- [Services UniFi](Services-UniFi)
- [Services Frigate](Services-Frigate)
- [Services mDNS Repeater](Services-mDNS-Repeater)

## Home Assistant
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Zone Activity AI](Home-Assistant-Zone-Activity-AI)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Home Assistant HACS Plugins](Home-Assistant-HACS-Plugins)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
- [Home Assistant Blueprints](Home-Assistant-Blueprints)
- [Home Assistant Packages](Home-Assistant-Packages)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Home Assistant Z-Wave Network](Home-Assistant-Z-Wave-Network)
- [Home Assistant Zigbee Lighting and Sensors](Home-Assistant-Zigbee-Lighting-and-Sensors)
- [Home Assistant NFC Entry](Home-Assistant-NFC-Entry)
- [Home Assistant Integrations Catalog](Home-Assistant-Integrations-Catalog)
- [Home Assistant Unified Climate Control](Home-Assistant-Unified-Climate-Control)
- [Home Assistant Device Inventories](Home-Assistant-Device-Inventories)
- [Home Assistant Troubleshooting](Home-Assistant-Troubleshooting)

## Storage
- [Storage NAS1](Storage-NAS1)
- [Storage NAS2](Storage-NAS2)
