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
- AI notifications degraded: confirm Frigate events, LLM script execution, and notify service mapping.
- Discovery/device flakiness: inspect radio topology, bridge repeaters, and protocol-specific coordinator health.

## Related
- [Operations Runbook](Operations-Runbook)
- [Home Assistant Packages](Home-Assistant-Packages)
- [Services Frigate](Services-Frigate)
