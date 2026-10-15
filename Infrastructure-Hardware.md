# Infrastructure Hardware

## Purpose
Capture the physical rack layout and host hardware roles used by the platform.

## Components / Files
- `infrastructure/hardware.md`

## How It Works
- Core systems are mounted in a 9U wall cabinet with dedicated switching, compute, and storage tiers.
- Key hosts:
  - Home Assistant Server (i7-7700T, HAOS)
  - NVR Server (i7-8700T + RTX A4000, Ubuntu)
  - NAS1 and NAS2 storage tiers
  - Beelink management host (Traefik/UniFi)
  - Pine64 MQTT broker
- Roaming MikroTik `Kuca-Roaming` (RB951Ui-2HnD, serial `628105BB1449`) is a travel router and is not installed in the cabinet. LAN `192.168.86.1/24`. See [Infrastructure Networking](Infrastructure-Networking).

## Operational Notes
- Hardware placement aligns with cable paths and thermal requirements in the rack.
- Beelink and NVR are multi-homed to optimize management vs workload paths.
- Storage and message-bus hosts are intentionally separated from HA runtime.
- `Kuca-Roaming` moves with travel. Its upstream SSID and passphrase live on the router, not in git.

## Troubleshooting
- Hardware instability after power events: validate switch/MSN watchdog dependencies.
- Throughput drops: verify each host is connected to intended switch ports and subnets.
- Thermal concerns: check cabinet airflow and fan operation before tuning services.

## Related
- [Infrastructure Switching](Infrastructure-Switching)
- [Infrastructure Proxmox](Infrastructure-Proxmox)
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
