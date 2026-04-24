# Services mDNS Repeater

## Purpose
Document multicast discovery bridging across segmented subnets.

## Components / Files
- `services/mdns_repeater.md`

## How It Works
- Container runs in host networking/privileged mode.
- Repeats mDNS packets across multiple interfaces (`enp1s0`, `enp2s0`, `vlan_wifi`, `vlan_iot`).
- Enables discovery-dependent protocols (AirPlay, Chromecast, printers) across otherwise isolated networks.

## Operational Notes
- Interface names must match host NIC/VLAN naming exactly.
- Keep service startup tied to host network readiness.
- Revisit interface list after NIC renames, OS upgrades, or VLAN redesign.

## Troubleshooting
- Discovery fails on one segment: verify interface exists and receives multicast.
- Cross-subnet visibility inconsistent: check firewall and IGMP/multicast handling.
- Post-reboot failure: inspect container runtime mode and command arguments.

## Related
- [Infrastructure Networking](Infrastructure-Networking)
- [Services UniFi](Services-UniFi)
