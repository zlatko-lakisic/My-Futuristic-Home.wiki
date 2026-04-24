# Infrastructure Proxmox

## Purpose
Document the virtualization layer and data-protection strategy for compute workloads.

## Components / Files
- `infrastructure/proxmox.md`

## How It Works
- Proxmox host runs mixed virtualization:
  - VMs for stronger isolation (Home Assistant OS, NVR workloads where applicable)
  - LXCs for lighter services
- Storage uses NVMe-backed host + VM pools with redundancy.
- Backup model uses snapshots and daily dumps to NAS1.

## Operational Notes
- Capture snapshots before major HA/integration changes.
- Keep VM disk placement aligned with redundancy pool assumptions.
- Ensure backup schedules complete before risky infrastructure updates.

## Troubleshooting
- VM performance regressions: inspect storage pool contention and host resource allocation.
- Backup failures: verify NAS1 reachability and backup target path capacity.
- Host networking issues: confirm uplink path to perimeter switch and gateway.

## Related
- [Infrastructure Hardware](Infrastructure-Hardware)
- [Storage NAS1](Storage-NAS1)
- [Operations Runbook](Operations-Runbook)
