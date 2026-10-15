# Infrastructure Networking

## Purpose
Document the multi-site network segmentation and routing model that isolates security domains while keeping automation and media traffic reliable.

## Components / Files
- `infrastructure/networking.md` — site diagrams (NYC + Mostar + torrent path)
- `infrastructure/networks.md` — subnet inventory
- `infrastructure/mikrotik_config.md` — NYC `Kuca` RouterOS
- `infrastructure/mikrotik_mostar_config.md` — Mostar `Kuca-Mostar` RouterOS
- `infrastructure/mikrotik_roaming_config.md` — travel router `Kuca-Roaming`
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
- **Roaming MikroTik (`Kuca-Roaming`, RB951Ui-2HnD)** is a travel router, not a rack device. LAN `192.168.86.0/24` on `nyc_bridge` (SSID `Kuca-Roaming-NYC`, ether2–5). SSID `Kuca-Roaming` sits on `roaming lan bridge`. Preferred WAN is ether1 DHCP (distance 2). `wlan_uplink` is the fallback (distance 3) when ether1 is down.
- Home ranges (`192.168.89.0/24`, `10.0.10.0/24`, `172.16.90.0/24`) keep L2TP down and masquerade out the uplink. Any other uplink enables L2TP at `172.16.91.25`. OpenVPN `172.16.91.24` stays disabled. WireGuard on this board is a disabled Mostar clone and is not the tunnel.
- The 2.4 GHz radio stays `frequency=auto`. `roaming-wifi-channel` points `scan-list` at the upstream SSID, because the virtual station only hears the master’s current channel. Open hotel Wi-Fi uses security profile `default`. `uplink-sp` is WPA2 and will not join a network with no passphrase.
- A hotel captive portal authorizes the `wlan_uplink` MAC. The form has to be opened over plain HTTP while L2TP is still down. The away script currently starts L2TP first, so the form does not load until that order is held.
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
- Roaming station stays on “searching”: the master picked its own channel. `roaming-wifi-channel` should narrow `scan-list` to the upstream SSID. Do not pin `frequency`.
- Roaming will not join an open hotel SSID while `wlan_uplink` uses `uplink-sp`. Switch that interface to security profile `default`.
- Hotel login page never appears: `nyc_bridge` is already marked into the L2TP tunnel. Hold L2TP and masquerade out `wlan_uplink` until the portal accepts that MAC.

## Related
- [Infrastructure Switching](Infrastructure-Switching)
- [Infrastructure Messaging](Infrastructure-Messaging)
- [Services mDNS Repeater](Services-mDNS-Repeater)
- [Storage NAS2](Storage-NAS2)
