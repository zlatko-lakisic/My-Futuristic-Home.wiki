# Project Overview

## Purpose
`My-Futuristic-Home` is a local-first smart home platform that combines segmented networking, self-hosted infrastructure, Home Assistant automations, and AI-assisted video analysis.

## Components / Files
- Root entrypoint: `README.md`
- Home Assistant scope: `homeassistant/`
- Infra docs: `infrastructure/`
- Services docs: `services/`
- Storage docs: `storage/`
- Operational scripts: `scripts/`

## How It Works
- The network is split into perimeter, home LAN, home WiFi, and isolated IoT segments.
- Home Assistant is the automation orchestrator and consumes sensors/events from local and cloud integrations.
- Frigate + GPU-backed inference provide camera detection pipelines and notification triggers.
- MQTT acts as a stable event bus between subsystems.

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
