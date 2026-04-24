# Services UniFi

## Purpose
Document UniFi wireless controller deployment and adoption path specifics.

## Components / Files
- `services/unifi.md`

## How It Works
- UniFi controller runs in Docker on Beelink with dual-network visibility.
- Device inform traffic uses custom port `8880` on house LAN IP to avoid unnecessary routing overhead.
- AP fleet is wired and centrally managed through controller/database containers.

## Operational Notes
- For manual adoption:
  - `set-inform http://192.168.89.6:8880/inform`
- Keep DB credentials and controller secrets out of committed production manifests.
- Ensure AP DHCP/static assignments remain consistent with controller expectations.

## Troubleshooting
- AP adoption failure: validate inform URL/port and AP L2 reachability.
- Controller UI inaccessible: verify perimeter binding and reverse-proxy path.
- Discovery instability: inspect switch uplinks and mDNS behavior between segments.

## Related
- [Infrastructure Networking](Infrastructure-Networking)
- [Infrastructure Switching](Infrastructure-Switching)
- [Services mDNS Repeater](Services-mDNS-Repeater)
