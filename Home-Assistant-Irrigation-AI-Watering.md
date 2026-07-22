# Home Assistant: Irrigation & AI Watering

![Smart garden — irrigation & AI watering banner](assets/smart_garden_banner.png)

## Purpose

Documents the **current** garden irrigation stack: HACS **Agentic Watering**, site zone catalogs, dusk/dawn blueprints, BHyve actuation, MQTT resume, backyard dashboard, and the **Jetson** OpenAI-compatible LLM endpoint from **Agentic Orchestration**.

**Audience:** operators debugging watering months later.

---

## Related repositories

| Repo | Role |
|------|------|
| [My-Futuristic-Home](https://github.com/zlatko-lakisic/My-Futuristic-Home) | Site YAML (`includes/`, instance package, dashboards, sync script) |
| [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering) | HACS integration, blueprint, generic script + REST packages (**v1.2.0** on HA) |
| [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration) | Jetson k3s coordinator / Ollama / plant-knowledge MCP |
| [hacs-msnswitch](https://github.com/zlatko-lakisic/hacs-msnswitch) | Power watchdogs including **Omega Jetson** outlet (**v1.0.6** on HA) |
| [docker-infrastructure](https://git.omega-it.solutions/omegait/docker-infrastructure.git) | Traefik + Warpgate for `ai-orchestrator.mostardesigns.com` |

In-repo deep dives:

- [`homeassistant/docs_ha/garden_agentic_watering.md`](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/homeassistant/docs_ha/garden_agentic_watering.md)
- [`infrastructure/jetson_agentic_orchestration.md`](https://github.com/zlatko-lakisic/My-Futuristic-Home/blob/main/infrastructure/jetson_agentic_orchestration.md)
- Plugin install: [hacs-agentic-watering docs/INSTALL.md](https://github.com/zlatko-lakisic/hacs-agentic-watering/blob/main/docs/INSTALL.md)

---

## What we are optimizing for

- **Right amount of water** from weather + soil + zone profiles — not a fixed nightly timer.
- **Trustworthy automation** with simulate mode and completion notifications that list **actual per-zone LLM decisions**.
- **Observable / resumable runs** via MQTT retained snapshot after HA restarts.
- **Hardware reality:** BHyve stations on a shared hub need settle time between `stop_watering` and the next `start_watering`.

---

## High-level architecture

![Smart garden — AI watering pipeline flow](assets/smart_garden_flow.png)

```mermaid
flowchart LR
  subgraph inputs [Inputs]
    OWM[OpenWeatherMap forecast]
    OM[Open-Meteo past precip 72h]
    REC[Recorder soil + valve history]
  end
  subgraph brain [Planning]
    BP[HACS blueprint]
    SCR[script.ai_sequential_watering]
    LLM[OpenAI-compat chat on Jetson]
  end
  subgraph act [Actuation]
    SEQ[Sequential zones]
    BHYVE[bhyve.start / stop_watering]
    MQTT[MQTT run snapshot]
  end
  OWM --> SCR
  OM --> SCR
  REC --> SCR
  BP --> SCR
  SCR --> LLM
  SCR --> SEQ --> BHYVE
  SCR --> MQTT
```

1. **Dusk** automation (sunset) and **dawn lawns** automation (sunrise, Jun 30–Sep 1) use blueprint `zlatko-lakisic/smart_sequential_watering.yaml`.
2. Blueprint invokes **`script.ai_sequential_watering`** with site `zones` + helpers from `homeassistant/includes/`.
3. Script: weather + history → optional baseline estimate → **per-zone LLM** (`0` skip or `2–25` minutes, probe-skip rules) → sequential BHyve.
4. LLM URL: `https://ai-orchestrator.mostardesigns.com/v1/chat/completions` → Traefik → Jetson NodePort **30487** / host Ollama.
5. MQTT topic `homeassistant/ai_watering/active_run_config` + resume automation after HA restart.

---

## Source of truth (repository paths)

| Area | Location |
|------|----------|
| HACS packages (generic) | HA `custom_components/agentic_watering/packages/*` — from [hacs-agentic-watering](https://github.com/zlatko-lakisic/hacs-agentic-watering) |
| Blueprint | `blueprints/automation/zlatko-lakisic/smart_sequential_watering.yaml` (HACS) |
| Site instance helpers / resume / simulate | `homeassistant/packages/smart_sequential_watering_instance.yaml` |
| Dusk zones | `homeassistant/includes/smart_watering_zones.yaml` (9 zones) |
| Dawn lawns zones | `homeassistant/includes/smart_watering_lawns_zones.yaml` |
| Blueprint inputs | `homeassistant/includes/smart_watering_*blueprint_input.yaml` |
| Automations | `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml`, `03b_ai_lawns_dawn_watering.yaml` |
| Manual BHyve UI | `packages/bhyve_manual_zone_resolve.yaml` + scripts |
| 7-day runtime charts | `packages/irrigation_zone_runtime_7d.yaml` |
| Backyard dashboard | `homeassistant/dashboards/backyard.yaml` |
| Package registration | `homeassistant/configuration.yaml` → `rest_command_ai_watering`, `smart_sequential_watering_script`, `smart_sequential_watering_instance` |

Live HA: `/config` via Samba `\\192.168.89.25\config`. Deploy with `scripts/sync_homeassistant_config.ps1` ([Operations Runbook](Operations-Runbook)).

---

## Live entities (Jul 2026)

| Entity | State / role |
|--------|----------------|
| `automation.ai_sequential_watering` | **on** — dusk |
| `automation.ai_sequential_watering_east_kitchen_lawns_dawn` | **on** — dawn lawns (seasonal) |
| `automation.ai_sequential_watering_resume_after_restart` | resume after HA start |
| `script.ai_sequential_watering` | main pipeline (HACS) |
| `script.ai_watering_simulate_test` | dry run |
| `input_select.ai_dusk_watering_ollama_model` | model picker |
| `sensor.ai_watering_active_run_config` | MQTT snapshot |

**Legacy (ignore):** `script.ai_dusk_sequential_watering`, `automation.ai_dusk_sequential_watering`, `automation.bhyve_ai_dusk_sequential_watering` — **unavailable/restored** after HACS migration. Older wiki references to `packages/ai_dusk_sequential_watering_script.yaml` are obsolete.

---

## Core concepts

### 1. Valve vs switch entities

Prefer **`valve.*`** for BHyve zones. Some stations still appear only as **`switch.*`** (e.g. historical Top Flowers / Zone 4 naming). Dashboard tiles must match **Developer tools → States**. Corn zone in the catalog uses `valve.flower_garden_back_lawn_time_zone_4_zone` (valve domain).

### 2. Same-hub sequential stations

After `bhyve.stop_watering`, the HACS script applies a settle delay before the next start. Pass **`minutes` as int**.

### 3. Weather signals

- OpenWeatherMap: forecast.
- Open-Meteo: past precipitation window (**72h** in current REST package).

### 4. Auth helpers

| Helper | Use |
|--------|-----|
| `input_text.ai_watering_ha_api_token` | Long-lived HA token for Recorder history (max **255**) |
| `input_text.ai_watering_openweathermap_api_key` | OWM |
| `input_text.ai_watering_llm_api_key` | Bearer for chat completions (if required) |
| `input_select.ai_dusk_watering_ollama_model` | Model id sent in the chat payload |

### 5. Simulate mode

`script.ai_watering_simulate_test` (or `simulate: true`) runs LLM planning without opening valves.

### 6. Completion notifications (plugin ≥ 1.2.0)

Notifications list **actual AI decisions** per zone (minutes or skip codes), not only the deterministic baseline estimate. Legend is documented in the [plugin wiki/README](https://github.com/zlatko-lakisic/hacs-agentic-watering).

---

## Jetson LLM backend

| Item | Value |
|------|--------|
| Host | `omega-jetson-orin.mostardesigns.com` / `172.16.90.20` |
| SSH | `zlatko.lakisic@172.16.90.20` |
| Checkout | `/var/projects/agentic-orchestration` |
| Deploy | `bash …/scripts/jetson-deploy.sh` |
| Coordinator | k3s NodePort **30487** (`agentic-orchestration` ns) |
| Ollama | host `:11434` |
| Public URL | `https://ai-orchestrator.mostardesigns.com` |

Full page: [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration).

**Ops note:** Align HA model helper options with models actually pulled on Jetson Ollama (as of Jul 2026 interrogation, host tags were primarily `llama3.2:3b` while HA still listed larger instruct models).

---

## Automation summary

| Automation | Trigger | Zones |
|------------|---------|-------|
| AI Sequential Watering at Dusk | sunset | Full catalog (`smart_watering_zones.yaml`) |
| AI Sequential Watering at Dawn | sunrise, Jun 30–Sep 1 | East Lawn + Kitchen Lawn |
| Resume after restart | HA start + `in_progress` | Remaining indices from MQTT snapshot |

---

## Operations

### Deploy site YAML

```powershell
powershell -ExecutionPolicy Bypass -File scripts/sync_homeassistant_config.ps1
```

Reload YAML / scripts / REST as needed. **Do not restart HA** unless explicitly required for HACS component updates.

### Upgrade HACS plugin

HACS → Agentic Watering → Download → restart HA once. Package include paths stay the same.

### Cancel a run

`script.turn_off` on `script.ai_sequential_watering`. Manually `bhyve.stop_watering` if a valve is still open.

### Manual watering UI

`input_select.bhyve_manual_zone` + `sensor.bhyve_zone_entity` + BHyve scripts.

---

## Troubleshooting

| Symptom | Direction |
|---------|-----------|
| 401 on history REST | Refresh `input_text.ai_watering_ha_api_token` (≤255 chars) |
| LLM failures / wrong model | Check Jetson Ollama tags vs `input_select.ai_dusk_watering_ollama_model`; curl `http://172.16.90.20:11434/api/tags` |
| Orchestrator UI down | `kubectl get pods -n agentic-orchestration`; `curl http://172.16.90.20:30487/api/ping` |
| Second zone missing in Orbit app | Settle delay / minutes int |
| Legacy `ai_dusk_*` entities unavailable | Expected after HACS cutover — use `ai_sequential_watering` |
| MQTT snapshot unavailable | Broker + retained topic; resume automation clears stale `in_progress` |

---

## Related wiki pages

- [Infrastructure Jetson Agentic Orchestration](Infrastructure-Jetson-Agentic-Orchestration)
- [Home Assistant Packages](Home-Assistant-Packages)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Home Assistant Automations](Home-Assistant-Automations)
- [Home Assistant Blueprints](Home-Assistant-Blueprints)
- [Operations Runbook](Operations-Runbook)
- [Documentation Source Map](Documentation-Source-Map)
- [Infrastructure Switching](Infrastructure-Switching) (MSNSwitch / Jetson power)
