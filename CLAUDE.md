# deskpaper — project context for Claude Code

Working title; Arno may rename it. This file is the short version. **`PLAN.md` is the full plan and the source of truth** — read it completely before doing anything.

## What this is
A battery-powered desk display: Raspberry Pi Pico 2 W + Waveshare 2.66" black/white e-paper module. It shows data from Arno's homelab Prometheus (Tempest rack fan controller, planet exporter, node_exporter hosts) plus clock and debug info. An MPU6050 switches pages by device orientation and wakes it on movement. Firmware is C++ on the Pico SDK.

## Status (paused 1 Dec 2026, evening)
- Planning is finished. **No code exists yet.** The repo holds `PLAN.md`, this file, `.gitignore`, `LICENSE` (MIT).
- Phase 0 has started: discovery is done (below), the question batch was sent to Arno, **no answers yet**.
- **Resume here:** re-send the open questions below in one batch, wait for answers, then scaffold (skeleton, pinned SDK, presets `pico2_w` / `pico_w` / `host`, `docs/decisions.md`, `secrets.example.cmake`) and fill in the build section at the bottom.
- The GitHub repo (`iamarno/deskpaper`) is **public**: never commit hostnames, IPs or anything from `secrets.cmake`; keep `deploy/` files generic or placeholder-based.

## Phase 0 discovery (1 Dec 2026)
- Dev machine: Arno's Mac, Apple Silicon, macOS. No Pico was connected by USB.
- Toolchain: **not installed** (no `cmake`, `ninja`, `arm-none-eabi-gcc`, `picotool`). Homebrew is there; `libpng` is installed. Only Pico SDK on disk is PlatformIO's bundled copy — do not use it; pin our own SDK in the repo.
- Tempest repo: `~/git/github/tempest`. MicroPython, so no C++ toolchain to copy. Metric names (an API there, see its CLAUDE.md): `rack_temperature_celsius`, `rack_humidity_percent`, `rack_pressure_hpa`, `fan_duty_percent`, `fan_step`, `fan_rpm`, `fan_info{step}`. Grafana/alert files in its `monitoring/`.
- planet-exporter repo: `~/git/github/planet-exporter` (Python). More metrics than PLAN.md lists, e.g. `planet_next_set_timestamp_seconds`, `planet_illuminated_fraction`, `planet_distance_au`, `planet_twilight_timestamp_seconds`, `planet_solar_noon_*`. Confirm against the live Prometheus before use.
- picolog: **not found** on this Mac or under that name on Arno's GitHub. No MPU6050 C++ code to reuse yet. (His GitHub also has `snowball`: MicroPython + e-paper, 2023 — maybe worth a look for panel notes, not code.)

## Decided — do not re-ask
- Board: Pico 2 W (RP2350), headers soldered. `pico_w` stays as a fallback build preset.
- Display: generic Waveshare "2.66inch e-Paper Module" (8-pin cable), black/white, partial refresh. Wired by jumper wires on SPI1.
- IMU: MPU6050 breakout, accelerometer only (gyro off).
- Power: one 18650 in a holder + TP4056-type USB-C charger board with protection, Schottky diode into VSYS.
- Language: C++ / Pico SDK ≥ 2.3.0. No MicroPython, no RTOS, no heap after startup.
- Low power: RP2350 P-state, wake by always-on timer or IMU pin, reset-on-wake with retained state.
- Prometheus: plain HTTP on the LAN, no auth. JSON via `jsmn`.
- Refresh: data every 5 minutes; minute-tick clock on the Overview page.
- Pages: Overview, Rack, Sky, Hosts, Debug. Six device orientations select the page.
- Display driver: written fresh. Waveshare's GPL demo is reference only; never copy it into the repo.
- Device self-metrics go to Prometheus through a Pushgateway (in v1).

## Open questions for Arno (send in one batch; none answered yet)
1. Prometheus URL. WiFi credentials: don't take them in chat — create `secrets.cmake` from the example and let Arno fill it in.
2. Where the Pushgateway should run (Docker Compose next to Prometheus?). Only write `deploy/` files; do not change anything on his hosts without asking.
3. Has the Raspberry Pi Debug Probe arrived? (Ordered 21 Nov. The low-power spike in Phase 2 waits for it.)
4. Which battery parts has he bought so far (charger board, holder, cell, diode)?
5. Will he connect the Pico 2 W to this Mac by USB (so Claude can flash and read logs)?
6. Where is picolog (other machine, other repo name)?
7. Which MPU6050 breakout board (e.g. GY-521 with power LED)?
8. OK to install the toolchain via Homebrew (`cmake`, `ninja`, `arm-none-eabi-gcc`, `picotool`)? SDK itself gets pinned in the repo.

## Rules
- Work phase by phase. Stop and report at the end of each phase; wait for Arno's go.
- Commit locally in small steps. **Arno pushes himself** — do not push unless he asks in that session; do not set up remotes.
- Never commit secrets. Never guess hostnames, metric names or hardware details — ask, or discover them (Prometheus API, existing repos).
- Measure instead of trusting forum numbers; record results in `docs/`.
- Arno handles the hardware and current measurements. The e-paper panel can only be checked by him or through the host simulator, so build the simulator first (Phase 1) and show him PNGs.
- Keep explanations short and in plain English. Arno reads C++ but does not write code day to day; he is an expert in infrastructure, Prometheus and networking — no need to explain those.
- Update this file when status or decisions change. Fill in the section below in Phase 0.

## Build / flash / test commands
_To be filled in during Phase 0 (CMake presets `pico2_w`, `pico_w`, `host`; simulator; unit tests; flashing)._
