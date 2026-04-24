# Infrastructure Messaging

## Purpose
Document MQTT backbone design and reliability assumptions.

## Components / Files
- `infrastructure/messaging.md`

## How It Works
- Mosquitto runs on dedicated Pine64 hardware (`192.168.89.26`) instead of shared compute hosts.
- HA, Zigbee2MQTT, Frigate, and other producers/consumers publish and subscribe through this broker.
- Cross-subnet access is intentionally constrained by network policy (for example IoT VLAN access to `1883`).

## Operational Notes
- Keep broker persistence enabled for resilient event continuity.
- Use industrial storage media for write endurance.
- Track DNS/static addressing consistency (`mqtt.mostardesigns.com` <-> broker IP).

## Troubleshooting
- Missed automations: verify broker service state and HA MQTT integration health.
- Client connect errors: check subnet policy and auth configuration.
- Intermittent IoT telemetry: inspect VLAN routing and firewall path to broker.

## Related
- [Infrastructure Networking](Infrastructure-Networking)
- [Home Assistant Architecture](Home-Assistant-Architecture)
- [Services Frigate](Services-Frigate)
