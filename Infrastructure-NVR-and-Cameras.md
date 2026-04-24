# Infrastructure NVR and Cameras

## Purpose
Document surveillance infrastructure, camera ingest topology, and storage flow.

## Components / Files
- `infrastructure/nvr.md`
- `infrastructure/cameras.md`
- `homeassistant/frigate_inventory.md`

## How It Works
- NVR host runs Dockerized AI/video stack with GPU acceleration (RTX A4000).
- Camera feeds are ingested over RTSP, decoded for detection, and persisted to NAS-backed storage.
- NVR uses three interface roles:
  - Perimeter management
  - House LAN camera ingress
  - Direct NAS2 storage backplane (`172.16.100.x`)

## Operational Notes
- Keep GPU runtime/toolkit healthy (`nvidia-smi`) before tuning Frigate pipelines.
- Preserve fstab automount options for NFS resiliency after reboot.
- Use sub-stream/object tracking strategy to control inference load.

## Troubleshooting
- Camera feed down: verify endpoint path (`axis-media/media.amp` or `/s0`) and local network reachability.
- Recording delays/dropouts: validate NAS2 direct link and NFS mount state.
- AI detection anomalies: review Frigate detector configuration and CodeProject.AI endpoint availability.

## Related
- [Services Frigate](Services-Frigate)
- [Storage NAS2](Storage-NAS2)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
