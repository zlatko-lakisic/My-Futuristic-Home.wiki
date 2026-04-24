# Storage NAS1

## Purpose
Document primary NVMe storage tier characteristics and usage.

## Components / Files
- `storage/nas1.md`

## How It Works
- NAS1 is the primary high-speed storage endpoint on perimeter network.
- Uses RAID5 across NVMe devices for balance of throughput and single-disk fault tolerance.
- Serves SMB/NFS workloads including backup targets and shared data access.

## Operational Notes
- Keep static addressing and DNS references aligned for backup jobs.
- Validate array health before large data migrations.
- Treat industrial boot media as critical for long-term node reliability.

## Troubleshooting
- Backup job failures: verify NFS export permissions and network path.
- Throughput anomalies: check switch link, drive health, and parity rebuild state.
- Access/auth issues: re-check SMB/NFS service config and client-side mounts.

## Related
- [Infrastructure Proxmox](Infrastructure-Proxmox)
- [Storage NAS2](Storage-NAS2)
