# Services Traefik

## Purpose
Document the edge proxy responsible for ingress routing and certificate lifecycle.

## Components / Files
- `services/traefik.md`

## How It Works
- Traefik runs on Beelink and handles HTTP/HTTPS plus selected TCP entrypoints.
- Docker provider is enabled with `exposedbydefault=false` to require explicit opt-in.
- Certificate flow:
  1. ACME certificates are stored in `acme.json`.
  2. `traefik-certs-dumper` extracts PEM assets.
  3. Certificates are distributed through shared storage for internal service reuse.

## Operational Notes
- Keep dashboard bound to internal perimeter interfaces.
- Review dynamic routing definitions for non-containerized services.
- Rotate and validate TLS assets when hostnames or upstreams change.

## Troubleshooting
- Route mismatch: inspect labels and dynamic route files.
- Certificate not updating: verify dumper container and storage mount path.
- Unexpected public exposure: re-check entrypoint binding and network ACLs.

## Related
- [Infrastructure Networking](Infrastructure-Networking)
- [Infrastructure Hardware](Infrastructure-Hardware)
