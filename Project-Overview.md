# Project Overview

## Purpose
`My-Futuristic-Home` is a local-first smart home platform that combines segmented networking, self-hosted infrastructure, Home Assistant automations, AI-assisted video analysis, and LLM-driven garden irrigation.

## Components / Files
- Root entrypoint: `README.md`
- Home Assistant scope: `homeassistant/`
- Infra docs: `infrastructure/` (includes Jetson Agentic Orchestration)
- Services docs: `services/`
- Storage docs: `storage/`
- Operational scripts: `scripts/`

## Related repos
- https://github.com/zlatko-lakisic/My-Futuristic-Home
- https://github.com/zlatko-lakisic/agentic-orchestration
- https://github.com/zlatko-lakisic/hacs-agentic-watering
- https://github.com/zlatko-lakisic/hacs-msnswitch
- https://git.omega-it.solutions/omegait/docker-infrastructure.git

## How It Works
- The network is split into perimeter, home LAN, home WiFi, and isolated IoT segments. Mostar dials back to NYC over L2TP. The travel router `Kuca-Roaming` does the same from `192.168.86.0/24` when it is not already on a home LAN.
- Home Assistant is the automation orchestrator and consumes sensors/events from local and cloud integrations.
- Frigate + GPU-backed inference provide camera detection pipelines and notification triggers.
- MQTT acts as a stable event bus between subsystems.
- Garden watering uses [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering) with LLM calls to the Jetson [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration) endpoint.

## Operational Notes
- Source-controlled Home Assistant config lives in `homeassistant/`.
- Live deployment target is `\\192.168.89.25\config` via `scripts/sync_homeassistant_config.ps1`.
- Keep secrets (`secrets.yaml`, `service_account.json`) on the HA host and out of Git.

## Troubleshooting
- If automations diverge from production behavior, run a pull sync before debugging.
- Validate dashboard routes and notification click paths after any Lovelace dashboard id changes.

## Related
- [Repository Structure](Repository-Structure)
- [Operations Runbook](Operations-Runbook)
- [Home Assistant Architecture](Home-Assistant-Architecture)
