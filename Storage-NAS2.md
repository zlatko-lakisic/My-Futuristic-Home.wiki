# Storage NAS2

## Purpose
Document the high-endurance SATA array and direct-attach storage role for surveillance workloads.

## Components / Files
- `storage/nas2.md`

## How It Works
- NAS2 provides management-plane connectivity on perimeter plus dedicated bridge for storage backplane.
- NVR writes recordings over direct link (`172.16.100.1/24` <-> `172.16.100.2`), reducing switch contention.
- NFS/SMB and replication workflows run from this array for surveillance and backup use cases.

## Operational Notes
- Preserve bridge member ports used for direct-attach topology.
- Keep NFS exports stable for Frigate/NVR volume mappings.
- Monitor SSD endurance and RAID health due to sustained recording write load.

## Troubleshooting
- Recording interruptions: verify direct-link cabling and bridge interface state.
- Mount errors on NVR: validate export path and NFS version/options.
- Replication lag: inspect disk health and network saturation.

## Related
- [Infrastructure NVR and Cameras](Infrastructure-NVR-and-Cameras)
- [Infrastructure Networking](Infrastructure-Networking)
