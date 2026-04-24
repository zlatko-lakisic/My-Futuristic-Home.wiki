# Infrastructure Networking

## Purpose
Document the network segmentation and routing model that isolates security domains while keeping automation traffic reliable.

## Components / Files
- `infrastructure/networking.md`
- `infrastructure/networks.md`
- `infrastructure/mikrotik_config.md`

## How It Works
- MikroTik hAP ac provides L3 routing and policy enforcement across:
  - `10.0.10.0/24` perimeter
  - `192.168.89.0/24` home LAN
  - `192.168.90.0/24` home WiFi VLAN
  - `172.16.90.0/24` IoT VLAN
- Direct storage backplane (`172.16.100.0/24`) links NAS2 and NVR for high-bandwidth recording flows.
- Internal Docker bridge networks (for example `172.20.0.0/24`) isolate service-to-service AI traffic.

## Operational Notes
- Keep controller and camera ingest paths on interfaces that minimize inter-VLAN routing load.
- Preserve direct NAS2 <-> NVR link assumptions before changing NFS mounts or camera retention.
- Validate firewall/NAT policy when introducing new IoT devices that rely on MQTT.

## Troubleshooting
- Cross-subnet discovery issues: verify mDNS repeater and VLAN interface mappings.
- High latency in camera workflows: confirm NVR traffic is using direct storage bridge path.
- Missing MQTT telemetry from IoT VLAN: inspect MikroTik rules for port `1883` forwarding.

## Related
- [Infrastructure Switching](Infrastructure-Switching)
- [Infrastructure Messaging](Infrastructure-Messaging)
- [Services mDNS Repeater](Services-mDNS-Repeater)
