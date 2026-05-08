# Home Assistant: Irrigation & AI Dusk Watering

![Smart garden — irrigation & AI watering banner](assets/smart_garden_banner.png)

## Purpose

This page documents the **AI-assisted dusk irrigation pipeline**, **BHyve zone control**, and related **dashboard** work. It explains **what** is implemented in the repo, **how** the pieces fit together, and **why** those choices matter for real yards, real hardware, and real weather—not only for Home Assistant mechanics.

**Audience:** future you, operators, and anyone debugging watering behavior months later.

---

## What we are optimizing for (real world)

- **Right amount of water:** Enough for plants and lawn health, not so much that we waste water, encourage disease, or saturate slopes.
- **Trustworthy automation:** Plans should reflect **recent rain**, **soil trends**, and **forecast**, not a fixed timer every night.
- **Observable behavior:** When something fails (API, hub, LLM), it should be diagnosable from HA—not a silent no-op in the Orbit app.
- **Hardware reality:** Orbit BHyve controllers expose **zones** that share **one hub**; cloud/WebSocket commands need **time to settle** between stations. Ignoring that produces “HA ran the script but the app never showed zone 2.”

---

## High-level architecture

Visual overview of how data flows from weather and Home Assistant into the LLM plan and out to BHyve zones:

![Smart garden — AI watering pipeline flow](assets/smart_garden_flow.png)

The same idea in an editable diagram (useful if the image above does not load):

```mermaid
flowchart LR
  subgraph inputs [Inputs]
    OWM[OpenWeatherMap forecast]
    OM[Open-Meteo past rain grid]
    REC[Recorder soil + valve history]
    HA_API[HA REST with Bearer token]
  end
  subgraph brain [Planning]
    OL[Ollama chat completions]
    PLAN[Per-zone minutes JSON]
  end
  subgraph act [Actuation]
    SEQ[Sequential repeat over zones]
    BHYVE[bhyve.start_watering / stop_watering]
  end
  OWM --> OL
  OM --> OL
  REC --> OL
  OL --> PLAN
  PLAN --> SEQ
  SEQ --> BHYVE
```

1. **Forecast** (OpenWeatherMap) and **past precipitation** (Open-Meteo hourly, summed) give different signals than “rain icon tomorrow”—past rain answers “did water actually reach the yard?”
2. **Recorder history** supplies soil sensor curves and **valve open→closed** intervals so the model (and you) see recent watering, not guesswork.
3. **Ollama** returns **strict JSON**: minutes per labeled zone; templates clamp minutes and map labels safely.
4. **Sequential watering** runs zones **one after another** via `bhyve.start_watering` → wait → `bhyve.stop_watering` → **settle delay** → next zone.

---

## Source of truth (repository paths)

| Area | Files |
|------|--------|
| Main script (sequence, zones, LLM prompt, watering loop) | `homeassistant/packages/ai_dusk_sequential_watering_script.yaml` (defines `script.ai_dusk_sequential_watering`) |
| REST commands (OWM, Open-Meteo, Recorder history, Ollama), helper for API token | `homeassistant/packages/rest_command_ai_watering.yaml` |
| Manual UI: friendly zone label → valve entity | `homeassistant/packages/bhyve_manual_zone_resolve.yaml` |
| Sunset automation (calls script) | `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml` |
| Manual start/stop/toggle scripts | `homeassistant/scripts.yaml` (`bhyve_start_selected_zone`, etc.) |
| Optional script fragments (mirrored from live `config/scripts/`, merged via `scripts.yaml`) | `homeassistant/scripts/*.yaml` (e.g. `ai_dusk_sequential_watering.yaml`, `bhyve_*.yaml`, `process_ai_analysis_and_notification.yaml`) |
| Backyard dashboard (irrigation tiles, soil ranking card) | `homeassistant/dashboards/backyard.yaml` |
| Package registration | `homeassistant/configuration.yaml` (`packages:` includes and `input_text` helpers where applicable) |

Live Home Assistant reads **`/config`** on the host. This project mirrors that via **`\\192.168.89.25\config`**; Git changes under `homeassistant/` must be **deployed** with `scripts/sync_homeassistant_config.ps1` (see [Operations Runbook](Operations-Runbook)).

---

## Core concepts

### 1. Valve entities (`valve.*`) vs `switch.*`

Home Assistant models irrigation zones as **valves** (open/closed, runtime semantics). The Orbit **bhyve** integration usually exposes zones as **`valve.*`**.

**Why it matters:** Dashboard tiles should use **`valve.*`** where that is the entity Home Assistant exposes. **Exception:** some stations still appear only as **`switch.*`** (e.g. **Top Flowers** and **Zone 4** on the flower-garden timer). Those tiles must reference the **`switch`** entity ID or Lovelace shows **Entity not found**. After renames, confirm IDs in **Developer tools → States**.

**Backyard dashboard — FLOWER BEDS & LAWN row (order, seven tiles):**

| # | Label / role | Domain | Entity ID (example) |
|---|----------------|--------|---------------------|
| 1 | East lawn | valve | `valve.east_lawn_timer_east_lawn_zone_zone` |
| 2 | East flower bed | valve | `valve.east_lawn_timer_flower_bed_zone_zone` |
| 3 | Top flowers | switch | `switch.flower_garden_back_lawn_time_top_flowers` |
| 4 | Back lawn | valve | `valve.flower_garden_back_lawn_time_back_lawn_zone_zone` |
| 5 | Slope kitchen left | valve | `valve.flower_garden_back_lawn_time_slope_kitchen_left_zone` |
| 6 | Front yard | valve | `valve.front_yard_controller_front_yard_zone` |
| 7 | Zone 4 | switch | `switch.flower_garden_back_lawn_time_zone_4_zone` |

**VEGETABLE GARDEN** row: three `valve.vegitable_garden_timer_*` zones (BHyve spelling **vegitable**); third tile is **zucchini & eggplant** (`valve.vegitable_garden_timer_zucchini_and_eggplant_zone_zone`).

### 2. Same hub, sequential stations (East Lawn + Flower Bed)

Physically, **East Lawn** and **Flower Bed** often share **one BHyve timer** (`east_lawn_timer`). Each zone is a **station** on that device. Stopping manual watering sends a WebSocket payload that clears manual mode for the device; starting the **next** station **immediately** can be **ignored or invisible** in the Orbit app until the hub finishes processing.

**Mitigation implemented:** After each `bhyve.stop_watering`, add a **fixed settle delay** (~45 seconds) before the next zone’s `start_watering`. Also pass **`minutes`** as an **integer** (`| int`) so the service receives the type the integration expects—matching manual scripts.

**Why it matters in the field:** Without settle time, “iteration two never showed in the app” is a classic symptom—not necessarily a wrong entity ID.

### 3. OpenWeatherMap forecast vs Open-Meteo **past** rain

- **OpenWeatherMap** (forecast API): good for **what might fall** in the next hours/days.
- **Open-Meteo** (historical/grid hourly precipitation): approximates **what already fell** at your location.

**Why it matters:** Forecast-only logic over-waters after a storm if the model never sees **verified recent rainfall**. Past-hour precipitation sums ground truth better than “cloudy tomorrow.”

### 4. Recorder API & long-lived access token

History REST (`/api/history/period/...`) requires authentication. A **long-lived access token** (Profile → Security) is stored in a helper—**not** as a fake `secrets.yaml` Bearer placeholder—because templates build `Authorization: Bearer {{ … }}` from **`input_text.ai_watering_ha_api_token`**.

**Why it matters:**

- **401 errors** if the token is missing or wrong—script still runs but soil/valve history is empty and plans degrade.
- **`input_text` max length is 255** in Home Assistant; do not set `max: 500` on that helper—it will fail validation.

### 5. LLM output as JSON (labels must match)

The prompt requires **strict JSON** with zone **labels** identical to the YAML list (e.g. `Flower Bed`, not `Flower bed`). Templates parse chat output, strip markdown fences, and build a **label → minutes** map.

**Why it matters:** Loose labels silently fall back to **default minutes** via `m.get(zone_label, 10)`, which looks “fine” but hides LLM typos. Prefer tight prompts and occasional inspection of the persistent notification **LLM plan** text.

**Template robustness:** Prefer `from_json(default={})` (and mapping-vs-string checks) so partially wrapped or edge responses do not abort the whole script with opaque Jinja errors.

### 6. Simulate mode (`simulate` field)

When **`simulate: true`**, the script still gathers weather/history and calls Ollama, but **does not** open valves; the notification shows **planned** minutes per zone.

**Why it matters:** Dry-run validation after changing prompts, models, or REST endpoints—without soaking the yard.

### 7. Backyard “SOIL MOISTURE” card (Statistics Graph Chart Card)

The card uses **`chart_mode: ranking`** (horizontal bars). Text is drawn on a **canvas** and inherits **theme CSS variables** (`--primary-text-color`, etc.). On dark panels, defaults can render **unreadable dark-on-dark** text.

**Mitigations used:**

- Explicit **`y_axis_color`** / **`state_color`** / **`pie_label_color`** (where applicable).
- **`card_mod`** forcing **`--primary-text-color`** / **`--secondary-text-color`** on `:host` / `ha-card` so canvas-resolved colors stay light on charcoal backgrounds.
- Removed an unused soil sensor row (**Peppers**) from the entity list to reduce clutter.

**Why it matters:** Irrigation decisions are glanced at quickly; illegible labels defeat the purpose of the card.

---

## Helpers & secrets (operational checklist)

| Item | Role |
|------|------|
| `input_text.ai_watering_ha_api_token` | Long-lived JWT for Recorder/history REST calls; max **255** characters. |
| `secret ollama_chat_model` | Chat completions model id for `POST …/v1/chat/completions` (not necessarily the same as an LLM Vision alias). |
| OpenWeatherMap / other secrets | As referenced in `rest_command` definitions—never commit real values. |

---

## Automation

- **Alias:** AI Dusk Sequential Watering  
- **Trigger:** Sun **sunset** (see `homeassistant/automations/03_bhyve_ai_dusk_watering.yaml`)  
- **Action:** `script.ai_dusk_sequential_watering` with default data (`simulate` defaults **false** unless passed).

Ensure **`initial_state`** / disable flags match whether you want unattended nightly runs.

---

## Operations

### Deploy changes from Git to HA

```powershell
powershell -ExecutionPolicy Bypass -File scripts/sync_homeassistant_config.ps1
```

Then reload YAML or restart HA so **`packages/`** and **`configuration.yaml`** merges apply.

### Cancel a long-running script

While `script.ai_dusk_sequential_watering` is running, call **`script.turn_off`** on **`script.ai_dusk_sequential_watering`** (Developer tools → Actions).  

**Caveat:** aborting the script does **not** guarantee valves close—manually **`bhyve.stop_watering`** for the active zone if needed.

### Manual watering from the UI

Dashboard **BHyve manual watering** uses **`input_select.bhyve_manual_zone`** and **`sensor.bhyve_zone_entity`** (from `bhyve_manual_zone_resolve`) plus duration; scripts in `scripts.yaml` mirror **`bhyve.start_watering`** patterns.

---

## Troubleshooting (quick reference)

| Symptom | Likely cause | Direction |
|--------|----------------|-----------|
| 401 on history REST | Missing/expired token in `input_text.ai_watering_ha_api_token` | Regenerate long-lived token; keep under 255 chars |
| Irrigation tiles **Unavailable** / **Entity not found** | Wrong domain: zone is **`valve.*`** but tile still **`switch.*`**, or the inverse (some zones are **switch-only**) | Match each tile to **States**; use [dashboard doc](Home-Assistant-Dashboards) entity table |
| Second zone “never appears” in Orbit app | Same-hub timing; commands too close | Confirm settle delay after `stop_watering`; confirm **`minutes`** int |
| Script errors on JSON | LLM returned non-JSON or markdown | Check notification snippet; tighten prompt; templates use safe `from_json` |
| Soil card text invisible | Canvas vs theme | `card_mod` theme vars + explicit axis/state colors |
| “Simulation” only | `simulate: true` passed | Call script without simulate or default **false** |

---

## Related wiki pages

- [Home Assistant Packages](Home-Assistant-Packages)
- [Home Assistant Dashboards](Home-Assistant-Dashboards)
- [Home Assistant Scripts and Templates](Home-Assistant-Scripts-and-Templates)
- [Home Assistant Automations](Home-Assistant-Automations)
- [Operations Runbook](Operations-Runbook)
- [Documentation Source Map](Documentation-Source-Map)
