# Infrastructure Switching

## Purpose
Document switch-tier responsibilities and critical port mappings used by core services.

## Components / Files
- `infrastructure/switching.md`
- `infrastructure/msn_switches.md`

## How It Works
- Tier 1 perimeter switching uses MikroTik CSS326 for server/management traffic.
- Tier 2 house distribution uses TP-Link TL-SG1024 + patch panel for general connectivity.
- VLAN and port role mapping support isolation, controller connectivity, and watchdog recovery paths.

## Operational Notes
- Maintain known port assignments for Beelink, NAS, NVR, and gateway uplinks.
- Keep watchdog-controlled power cycle logic documented with switch dependencies.
- Validate switch management access before network maintenance windows.

## Troubleshooting
- Host unreachable on expected subnet: verify physical port and switch role mapping.
- Adoption/discovery issues (AP/camera): check house LAN uplinks and controller-facing ports.
- Recovery automation ineffective: validate MSNSwitch power paths and control endpoints ([hacs-msnswitch](https://github.com/zlatko-lakisic/hacs-msnswitch)), including basement NAS2 / Omega Jetson outlets used by [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration).

## Related
- [Infrastructure Networking](Infrastructure-Networking)
- [Infrastructure Hardware](Infrastructure-Hardware)
- [Services UniFi](Services-UniFi)
