# deskpaper — project context for Claude Code

Working title; Arno may rename it. This file is the short version. **`PLAN.md` is the full plan and the source of truth** — read it completely before doing anything.

## What this is
A battery-powered desk display: Raspberry Pi Pico 2 W + Waveshare 2.66" black/white e-paper module. It shows data from Arno's homelab Prometheus (Tempest rack fan controller, planet exporter, node_exporter hosts) plus clock and debug info. An MPU6050 switches pages by device orientation and wakes it on movement. Firmware is C++ on the Pico SDK.

## Status (1 Dec 2026)
- Planning is finished. **No code exists yet.** This folder holds only the plan.
- Next step: Phase 0 in `PLAN.md` (clarify the few open items, scaffold the repo).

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

## Ask Arno at the start (one batch)
1. Prometheus URL and WiFi credentials (they go into the gitignored secrets file, never into git).
2. Where the Pushgateway should run. Do not change anything on his hosts without asking.
3. Has the Raspberry Pi Debug Probe arrived? (Ordered 21 Nov. The low-power spike in Phase 2 waits for it.)
4. Which battery parts has he bought so far (charger board, holder, cell, diode)?
5. Which machine is this running on, and is the Pico 2 W connected to it by USB?
6. Are the picolog, Tempest and planet-exporter repos on this machine? If yes, where? Reuse their conventions, toolchain setup and MPU6050 code.
7. Which MPU6050 breakout board (e.g. GY-521 with power LED)?

## Rules
- Work phase by phase. Stop and report at the end of each phase; wait for Arno's go.
- Commit locally in small steps. **Arno pushes himself** — do not push, do not set up remotes.
- Never commit secrets. Never guess hostnames, metric names or hardware details — ask, or discover them (Prometheus API, existing repos).
- Measure instead of trusting forum numbers; record results in `docs/`.
- Arno handles the hardware and current measurements. The e-paper panel can only be checked by him or through the host simulator, so build the simulator first (Phase 1) and show him PNGs.
- Keep explanations short and in plain English. Arno reads C++ but does not write code day to day; he is an expert in infrastructure, Prometheus and networking — no need to explain those.
- Update this file when status or decisions change. Fill in the section below in Phase 0.

## Build / flash / test commands
_To be filled in during Phase 0 (CMake presets `pico2_w`, `pico_w`, `host`; simulator; unit tests; flashing)._
