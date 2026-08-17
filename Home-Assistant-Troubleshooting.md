# Home Assistant Troubleshooting

## Purpose
Provide a practical checklist for diagnosing configuration, automation, and integration regressions.

## Components / Files
- `homeassistant/README.md`
- `homeassistant/docs_ha/radio_topology.md`
- `homeassistant/docs_ha/frigate_setup.md`
- `homeassistant/packages/nvr_top_processes.yaml`
- `homeassistant/packages/nvr_glances_top_processes.py`

## How It Works
- Typical incident workflow:
  1. Pull latest live config into repo if needed.
  2. Validate YAML structure and include targets.
  3. Reload YAML/restart HA.
  4. Inspect logs for template, command_line, MQTT, or integration errors.
  5. Verify dependent services (MQTT, Frigate, NFS, network paths).

## Operational Notes
- Use targeted checks after deploy:
  - notification actions/routes
  - package-derived entities
  - dashboard critical sensors
- Keep troubleshooting tied to documented topology to avoid misrouting assumptions.

## Troubleshooting
- `command_line` package sensors absent: verify both YAML and Python helper were deployed.
- AI notifications degraded: confirm Frigate zone occupancy, Comstar Vision / Frigate run, junk/fallback helpers (`gate_ai_last_*`), and notify service mapping. See [Zone Activity AI](Home-Assistant-Zone-Activity-AI).
- Gate AI without people: FALLBACK may still notify “gate opened” with GIF; PEOPLE requires classification or Frigate person fallback.
- Discovery/device flakiness: inspect radio topology, bridge repeaters, and protocol-specific coordinator health.

### Mikrotik Router (HACS / `tomaae/homeassistant-mikrotik_router`)

On **Home Assistant 2026.x** / **Python 3.14**, bundled **`librouteros`** expects **`login_method`** (singular) instead of **`login_methods`**, which produces: `connect() got an unexpected keyword argument 'login_methods'`. A **`KeyError`** for the API username in **`coordinator.get_access`** can follow bad or partial `/user` data. **Workaround:** track open fixes (e.g. [PR #484](https://github.com/tomaae/homeassistant-mikrotik_router/pull/484), [PR #489](https://github.com/tomaae/homeassistant-mikrotik_router/pull/489)) or patch `custom_components/mikrotik_router/` until merged. See upstream [Mikrotik Router](https://github.com/tomaae/homeassistant-mikrotik_router) repo.

### Backyard dashboard “Entity not found” on BHyve tiles

Usually a **stale Lovelace** reference (YAML on disk not deployed) or an entity that **migrated** from `valve.*` to **`switch.*`**. Confirm the entity exists in **States**; align `backyard.yaml` and run [Operations Runbook](Operations-Runbook) **Push**.

## Related
- [Operations Runbook](Operations-Runbook)
- [Home Assistant Packages](Home-Assistant-Packages)
- [Services Frigate](Services-Frigate)
