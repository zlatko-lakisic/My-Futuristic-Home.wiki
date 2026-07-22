# Infrastructure: Jetson Agentic Orchestration

## Purpose

Document the **Omega Jetson Orin** edge host that runs [Agentic Orchestration](https://github.com/zlatko-lakisic/agentic-orchestration) on k3s and supplies the OpenAI-compatible LLM API used by garden watering and the orchestrator web UI.

## Components

| Item | Value |
|------|--------|
| Hostname | `omega-jetson-orin.mostardesigns.com` |
| IP | `172.16.90.20` (IoT WLAN) |
| SSH | `zlatko.lakisic@172.16.90.20` |
| Repo checkout | `/var/projects/agentic-orchestration` |
| GitHub | https://github.com/zlatko-lakisic/agentic-orchestration |
| Public UI/API | https://ai-orchestrator.mostardesigns.com → NodePort **30487** |
| Power | MSNSwitch basement “Omega Jetson” — [hacs-msnswitch](https://github.com/zlatko-lakisic/hacs-msnswitch) |

In-repo mirror: [`infrastructure/jetson_agentic_orchestration.md`](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/infrastructure/jetson_agentic_orchestration.md).

## How it works

1. Single-node **k3s** cluster; namespace `agentic-orchestration`.
2. **Coordinator** Deployment (web UI + orchestrator) exposed as NodePort `30487`.
3. **Warm pool** + **delegation broker** workers; execution backend `kubernetes`.
4. Host **Ollama** on `:11434` (`OLLAMA_API_BASE=http://host.k3s.internal:11434` inside cluster).
5. HostPath mounts for Jetson MCP catalogs, plant-knowledge MCP config, RAG sources, OpenClaw workspace, and hotfix ConfigMaps.
6. Traefik (docker-infrastructure) terminates TLS and Warpgate-authenticates the UI; `/v1/*` can bypass Warpgate for LAN clients (Home Assistant watering).

### Deploy on device

```bash
bash /var/projects/agentic-orchestration/agentic-orchestration-tool/scripts/jetson-deploy.sh
```

Git pull only — do not SCP app trees.

### Health checks

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get pods,svc,deploy -n agentic-orchestration -o wide
curl -sS http://127.0.0.1:30487/api/ping
curl -sS http://127.0.0.1:30487/api/host-metrics
curl -sS http://127.0.0.1:11434/api/tags
```

## Home Assistant consumers

- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering) — `llm_api_url: https://ai-orchestrator.mostardesigns.com/v1/chat/completions`
- [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering)

## Operational notes (Jul 2026 snapshot)

- Coordinator image tag in-cluster: `ghcr.io/zlatko-lakisic/agentic-orchestrator-coordinator:v1.12.0` (repo VERSION may be ahead; hotfixes mount newer Python/JS from ConfigMaps).
- Warm pool can crash-loop if hotfix `runner.py` imports modules missing from the pinned worker image (e.g. `crewai_mcp_normalize`). Coordinator UI/API can still be up.
- Keep Ollama model tags in sync with HA `input_select.ai_dusk_watering_ollama_model`.
- Glances entities `sensor.omega_jetson_orin_*` on the infrastructure dashboard are separate from orchestrator host-metrics.

## Related

- [Home Assistant Irrigation & AI Watering](Home-Assistant-Irrigation-AI-Watering)
- [Services Traefik](Services-Traefik)
- [Infrastructure Switching](Infrastructure-Switching)
- [Documentation Source Map](Documentation-Source-Map)
- Product docs: [agentic-orchestration README](https://github.com/zlatko-lakisic/agentic-orchestration#readme)
