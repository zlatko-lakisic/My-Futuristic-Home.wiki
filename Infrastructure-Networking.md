# Infrastructure Networking

## Purpose
Document the multi-site network segmentation and routing model that isolates security domains while keeping automation and media traffic reliable.

## Components / Files
- `infrastructure/networking.md` — site diagrams (NYC + Mostar + torrent path)
- `infrastructure/networks.md` — subnet inventory
- `infrastructure/mikrotik_config.md` — NYC `Kuca` RouterOS
- `infrastructure/mikrotik_mostar_config.md` — Mostar `Kuca-Mostar` RouterOS
- `infrastructure/mikrotik_mostar_public_wan_ip.rsc` — Mostar public IP → HA
- `storage/nas2.md` — OMV, storage bridge, torrent macvlan

## How It Works
- **NYC MikroTik (`Kuca`)** provides L3 routing and policy enforcement across:
  - `10.0.10.0/24` perimeter
  - `192.168.89.0/24` home LAN
  - `192.168.90.0/24` home WiFi VLAN
  - `172.16.90.0/24` IoT VLAN
  - `172.16.55.0/29` torrent VLAN (qBittorrent → Mostar)
  - `172.16.91.0/27` VPN / L2TP endpoints
- **Mostar MikroTik (`Kuca-Mostar`)** sits behind ISP CPE NAT (`192.168.100.100`), dials NYC via L2TP/IPsec (`172.16.91.30`), and NATs torrent traffic out the local ISP path.
- Direct storage backplane (`172.16.100.0/24`) links NAS2 and NVR for high-bandwidth recording flows.
- Internal Docker bridges (for example NVR `172.20.0.0/24`, NAS2 `172.16.101.0/24`) isolate service-to-service traffic.

## Operational Notes
- Keep controller and camera ingest paths on interfaces that minimize inter-VLAN routing load.
- Preserve direct NAS2 ↔ NVR link assumptions before changing NFS mounts or camera retention.
- Validate firewall/NAT policy when introducing new IoT devices that rely on MQTT.
- Torrent marked route on NYC must use L2TP gateway `172.16.91.30` while WireGuard is disabled.
- Mostar `:global PublicIP` feeds `sensor.mikrotik_mostar_environment_publicip` for the Infrastructure dashboard.

## Troubleshooting
- Cross-subnet discovery issues: verify mDNS repeater and VLAN interface mappings.
- High latency in camera workflows: confirm NVR traffic is using direct storage bridge path.
- Missing MQTT telemetry from IoT VLAN: inspect MikroTik rules for port `1883` forwarding.
- qBittorrent shows NYC WAN IP: check NYC `torrent_over_mostar` route is **Active** via `172.16.91.30`, flush connections from `172.16.55.2`, restart qBittorrent to refresh detected external IP.
- Mostar PublicIP equals NYC: ensure `hacs-public-wan-ip` uses resolve-once + HTTP-by-IP (hostname fetch follows L2TP).
- Mostar PublicIP empty after daily reboot: script/scheduler need `ftp` policy (ROS 7.13+ `/tool fetch`); without it interactive runs work but scheduler fetch fails.

## Related
- [Infrastructure Switching](Infrastructure-Switching)
- [Infrastructure Messaging](Infrastructure-Messaging)
- [Services mDNS Repeater](Services-mDNS-Repeater)
- [Storage NAS2](Storage-NAS2)
