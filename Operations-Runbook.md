# Operations Runbook

## Purpose
This runbook covers the safe workflow for syncing Home Assistant configuration between Git and the live host.

## Components / Files
- Sync script: `scripts/sync_homeassistant_config.ps1`
- Repo source: `homeassistant/`
- Live target: `\\192.168.89.25\config`
- Includes: `configuration.yaml`, `scripts.yaml`, `automations.yaml`, `templates.yaml`, `scenes.yaml`, `mqtt.yaml`, plus `automations/`, `dashboards/`, `packages/`, `www/`, `blueprints/`

## How It Works
- Default action is **Push** (`homeassistant/` -> live `/config`).
- Pull mode imports live config into Git (`-Direction Pull`).
- Pull excludes `secrets.yaml` and `service_account.json`.
- Pull skips `www/community`, `www/tmp`, and `www/snapshots`.

## Operational Notes
- Push after review/commit:
  - `powershell -ExecutionPolicy Bypass -File scripts/sync_homeassistant_config.ps1`
- Pull before large edits or incident analysis:
  - `powershell -ExecutionPolicy Bypass -File scripts/sync_homeassistant_config.ps1 -Direction Pull`
- Override destination with `-ConfigRoot` when deploying to another HA host.

## HAOS host SSH
- Port **22222** (`root`, key-only). Allowlist is the same LAN CIDRs as `packages/scrub_local_ip_bans.py`.
- Details: repo `homeassistant/docs_ha/haos_ssh.md`.

## Troubleshooting
- `Config path not reachable`: verify SMB path and credentials to `\\192.168.89.25\config`.
- Missing repo files: script logs "Skip missing file/source" warnings; create missing file or adjust include model.
- After deploy, run Home Assistant YAML reload/restart and check logs for package/template parse errors.

## Related
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering) — deploy site YAML before validating dusk/dawn watering or irrigation dashboard edits; HACS plugin upgrades need HA restart
- [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration) — LLM endpoint health for watering
- [Home Assistant Troubleshooting](Home-Assistant-Troubleshooting)
