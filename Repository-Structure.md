# Repository Structure

## Purpose
This page defines what each top-level directory owns and where to place new changes.

## Components / Files
- `README.md`: high-level platform summary + related GitHub repo index
- `infrastructure/`: physical and logical infra docs (networking, switching, hardware, Proxmox, NVR, **Jetson Agentic Orchestration**)
- `services/`: service-level docs for Traefik (incl. ai-orchestrator), UniFi, Frigate, mDNS repeater
- `storage/`: NAS platform documentation
- `homeassistant/`: runtime HA configuration and HA-specific documentation (`docs_ha/garden_agentic_watering.md`)
- `scripts/`: operational tooling (sync and maintenance helpers)
- `assets/`: media assets used by repository/wikilinks

Sibling / external repos (not in this tree): [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration), [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering), [hacs-msnswitch](https://github.com/zlatko-lakisic/hacs-msnswitch), docker-infrastructure.

## How It Works
- Markdown docs are the documentation source of truth.
- `homeassistant/` mirrors the deployable YAML bundle and its supporting docs.
- Wiki pages aggregate and normalize these sources for operations and onboarding.

## Operational Notes
- Keep architecture docs in the matching domain folder, not mixed into unrelated sections.
- Keep host/runtime secrets out of repository content.
- Update both docs and implementation files when behavior changes (e.g., dashboard IDs, automation paths).

## Troubleshooting
- If a link is stale, check if target doc moved folders (example: UniFi docs are under `services/`).
- If a documented service exists without a markdown page, add a "Not yet documented" note in wiki until source docs are created.

## Related
- [Documentation Source Map](Documentation-Source-Map)
- [Project Overview](Project-Overview)
