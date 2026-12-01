# PLAN — Pico 2 W e-paper desk display for Prometheus data (C++)

Working title: `deskpaper` (rename freely).
Audience: Claude Code. Owner: Arno. Language of code, comments, docs: English.

## 1. Goal

A small wireless desk display:

- Raspberry Pi **Pico 2 W** (RP2350) + Waveshare 2.66" e-paper (296×152, black/white). A Pico W (RP2040) is the fallback board; keep board-specific code behind the `Power` interface so both can build.
- Shows data from the homelab Prometheus (Tempest rack fan controller, planet exporter, node_exporter hosts) plus local info (date/time, system, debug)
- Runs from one rechargeable 18650 lithium-ion cell, charged over its own USB-C port
- Reports its own health (battery, WiFi signal, wake count) to Prometheus through a Pushgateway
- An MPU6050 switches pages by how the device is oriented, and wakes it on movement
- Firmware in **C++ on the Pico SDK** (same approach as picolog)

Non-goals for v1: touch input, OTA updates, a web UI, an enclosure design (only its constraints, see §7).

## 2. Decisions (answered by Arno, 21 Nov 2026)

Hardware:
- Board: **Pico 2 W**, headers soldered. Chosen for its power-down state (§3).
- Display: Waveshare **2.66inch e-Paper Module** — the generic board with the 8-pin cable, not the plug-on Pico version. Back label shows no "(B)" → black/white panel with partial refresh. Wired with jumper wires; pins are our choice (§4).
- IMU: MPU6050 breakout, same type as in picolog (he has several).
- Battery: one **18650** cell in a holder, charged by a **TP4056-type USB-C charger board with protection** (§4).
- A Raspberry Pi Debug Probe is ordered. Until it arrives: flash via BOOTSEL/`picotool`, log over USB. Schedule the low-power spike (Phase 2) for when the probe is there.

Software and behaviour:
- C++ / Pico SDK, not MicroPython.
- Prometheus: plain HTTP on the LAN, no auth. Arno provides the URL in Phase 0; never guess hostnames.
- Data refresh on battery: every 5 minutes.
- Clock: minute tick on the Overview page via partial refresh (knowingly more frequent than Waveshare's ≥180 s advice); full refresh every 30 partials.
- Page switching: six orientations (table in §5).
- Pages: all five (Overview, Rack, Sky, Hosts, Debug); exact content is agreed on the simulator PNGs.
- Display driver: written fresh from the datasheet; Waveshare's demo is reference only, no code copied (their repo is GPL-3.0).
- JSON parser: `jsmn`.
- Device self-metrics: **yes, in v1, via Pushgateway** (§5).

Still open:

| # | Item | Notes |
|---|---|---|
| O1 | Prometheus URL, WiFi credentials | Given by Arno in Phase 0; go into the gitignored secrets file. |
| O2 | Where the Pushgateway runs | Arno's homelab (Docker Compose next to Prometheus is the likely place). Ask before changing anything on his hosts. |

## 3. Facts to design around (verified Nov 2026; re-check before relying on them)

Display (Waveshare):
- 296×152, 1-bit, SPI. Frame buffer = 5 624 bytes. Partial refresh ~300 ms, full refresh ~5–6 s.
- Module connector: VCC (3.3 V), GND, DIN, CLK, CS, DC, RST, BUSY. Some board revisions add a PWR pin and have small configuration switches (SPI mode / display type) — check the board against the Waveshare manual before wiring; 4-wire SPI is what we use.
- Reference only (GPL-3.0, do not copy): `github.com/waveshareteam/Pico_ePaper_Code` → `c/lib/e-Paper/EPD_2in66.c`. Running the unmodified demo once as a wiring check is fine; it does not go into the repo.
- Waveshare guidance: do not use partial refresh forever (full refresh after several partials); put the panel to sleep after every update; refresh at least once per 24 h; recommended refresh interval ≥ 180 s; operating range 0–50 °C. The minute-tick clock deliberately goes below 180 s (Arno's decision); watch for ghosting and tune the full-refresh cadence.
- Panel draws practically nothing while asleep; the image persists.

Board power (official SDK figures for boards without WiFi, measured at VSYS; must be re-measured on this build):

| State | Pico (RP2040) | Pico 2 (RP2350) | Wake sources |
|---|---|---|---|
| Sleep | 7.3 mA | 5.9 mA | timer, GPIO |
| Dormant | 0.95 mA | 3.3 mA | GPIO; timed variants exist in the SDK |
| P-state (powman power-down, RP2350 only) | — | ~0.18–0.25 mA depending on retained SRAM | always-on timer, up to 4 GPIOs |

- The RP2350 **P-state** is the reason for choosing the Pico 2 W: lowest current, and it wakes on both things this design needs (timer tick and the IMU interrupt pin).
- SDK support: `pico_low_power` and `pico_aon_timer` (Pico SDK ≥ 2.3.0), `hardware_powman`. Example: `pico-examples` → `powman`. The library is new: a Nov 2026 write-up reports a Pico 2 W stuck at 3.5 mA in dormant plus SDK bugs, and forum posts report glitchy GPIO wake-ups. Treat low power as a spike with measurements, not as a given.
- Assume waking from a P-state restarts the firmware (core power domain was off). Design for **reset-on-wake**: app state (page, cached values, counters, last frame hash) lives in a small struct in retained SRAM or powman scratch registers, with a checksum; cold boot if invalid. Verify against the SDK docs what is actually retained and resumable.
- The Pico 2 W figures will be higher than the table: the CYW43 chip adds leakage even when powered down. Shut it down fully (`cyw43_arch_deinit()`, WL_ON low) before sleeping; measure.
- RP2350 erratum E9 (older chip steppings): internal pull-downs are unreliable. Do not depend on an internal pull-down for the wake pin; drive it push-pull from the MPU6050 or use an external resistor.
- Active, WiFi off: ~16–40 mA reported. WiFi on: ~40–80 mA.
- Watchdog: use it only while awake (feed it in the network poll loop); make sure it cannot fire during sleep.
- Fallback board Pico W (RP2040): no P-state. Best case is dormant at ~0.95 mA (pin wake; timed wake needs checking), or sleep at ~7 mA. `pico-extras` → `pico_sleep` is the older API for it.

Battery sensing on Pico W / Pico 2 W (same wiring):
- VSYS/3 is on ADC3 (GPIO29), shared with the WiFi chip's SPI clock; GPIO25 must be high and the WiFi driver must not be using the bus. Use the method from `pico-examples/adc/read_vsys` (`power_status.c`). Simplest: read VSYS before WiFi init. Fallback: external divider on ADC0 (GP26).
- USB present: `cyw43_arch_gpio_get(CYW43_WL_GPIO_VBUS_PIN)` (needs the CYW43 driver up). With USB plugged, VSYS shows USB voltage, not battery level.

MPU6050:
- Full power (gyro+accel): ~3.8 mA. Accel only: ~0.5 mA. Low-power accel cycle mode: ~10–140 µA depending on rate.
- Motion-detect interrupt is reported **not to fire in cycle mode**. Test it; fallback is accel-only normal mode (~0.5 mA), gyro in standby.
- No hardware tap detection outside the DMP → classify tap/shake in software after wake.
- Orientation needs only the accelerometer (gravity vector). Keep the gyro off.
- GY-521 boards carry a power LED and an LDO that add standing current. Measure; removing the LED is Arno's call.

Rough battery estimate (replace with measurements): 5-minute fetch cycle, ~6 s awake at ~60 mA → ~1.2 mA average, + ~0.3–0.5 mA board in P-state (guess for the W variant), + ~0.5 mA IMU, + ~0.4 mA for the minute tick while the Overview page is showing (about 1 s awake per minute, no WiFi) ≈ 2–2.5 mA → a 3 000 mAh 18650 lasts on the order of 7 weeks (5 weeks at 2 000 mAh). With the board asleep at this level, the WiFi bursts and the IMU dominate; those are the knobs to tune (fetch interval, IMU low-power mode). On a Pico W in sleep mode (~7 mA) a 3 000 mAh cell would last about 2 weeks.

## 4. Hardware

```
 USB-C (charging)
      │
 TP4056 charger + protection ──OUT+──►|── VSYS ── Pico 2 W ── SPI1 ──► e-paper module (8-pin cable)
      │ B+/B−                Schottky      │  ├─ I2C0 (GP4 SDA, GP5 SCL) ──► MPU6050
   18650 in holder                         │  ├─ GP6 ◄── MPU6050 INT (wake)
                                           │  ├─ UART0 (GP0/GP1) ──► Debug Probe "U" port (log)
                                           │  ├─ SWD ──► Debug Probe "D" port (flash, debug)
                                           │  ├─ micro-USB: flashing only (does not charge the cell)
                                           │  └─ ADC3 + VBUS sense: battery, USB
```

Display wiring (jumper wires, SPI1): DC=GP8, CS=GP9, CLK=GP10, DIN=GP11, RST=GP12, BUSY=GP13, VCC=3V3(OUT), GND. These match Waveshare's Pico boards, so their demo runs unmodified.

Battery (decided): one 18650 + TP4056-type USB-C charger board with protection.

- Wiring: cell holder → B+/B− on the charger board; OUT+ → Schottky diode (e.g. 1N5817) → VSYS; OUT− → GND. The diode stops the Pico's own USB from back-feeding the cell. The Pico's VSYS input accepts 1.8–5.5 V, so no boost converter is needed.
- Two USB ports: USB-C on the charger board charges the cell; the Pico's micro-USB is for flashing and powers the Pico while plugged, but does not charge.
- Nothing on this path draws current permanently with USB unplugged (charger LEDs only light while charging). Verify by measurement in Phase 5.
- Things to check when buying and building:
  - Board has the protection circuit (DW01-type IC + dual MOSFET, separate OUT+/OUT− pads), not the charger-only version.
  - Many cheap USB-C TP4056 boards lack the two CC resistors and then only charge from a USB-A-to-C cable, not from C-to-C chargers. Prefer a board that has them.
  - Default charge current is 1 A: fine for an 18650 of 2 000 mAh or more.
  - These boards have no reverse-polarity protection: inserting the cell backwards destroys the board. Mark polarity on the holder and the case.
  - After inserting a cell, the protection circuit may stay off until USB-C power is applied once.
  - Protected 18650 cells are a few mm longer and may not fit a standard holder; with the board's protection, an unprotected cell from a reputable brand is fine.
- Firmware consequences:
  - The measured VSYS is the cell voltage minus the diode drop (roughly 0.2–0.4 V, load-dependent). Calibrate once against a multimeter; store the offset in config.
  - The board's own cut-off is very low (about 2.5 V). Firmware treats ~3.3 V cell voltage as "battery low": draws the low-battery frame, then stops fetching and refreshing.
  - Charging state is not visible to the Pico (separate USB port). Optional later: wire the charger's status LED signals to GPIOs.

Alternatives considered and dropped: Pimoroni LiPo SHIM for Pico (always-on LED, retired product), Waveshare Pico-UPS-B (monitoring chip and LED run permanently).

All pins live in one header (`board_config.h`). GP4/GP5/GP6 are suggestions. Deliver a wiring diagram as SVG in `docs/`.

## 5. Software architecture

### Core rule
Split portable logic from hardware glue, so everything that can be tested on the host is tested on the host:

```
core/        pure C++ (no Pico SDK includes): canvas, fonts, ui, pages,
             prom response parser, PromQL URL encoding, local-time/DST,
             orientation classifier, self-metrics text encoder, app state machine
platform/pico/   SDK glue: epd driver, mpu6050, wifi, http (GET + POST), ntp, power/sleep, adc
platform/host/   fakes + PNG writer for the simulator and tests
app/main.cpp     wiring of core + platform/pico, wake loop
tools/sim/       host binary: pages + fixture JSON -> PNG
tests/           host unit tests (doctest or Catch2)
docs/            wiring.svg, decisions.md, power-measurements.md
cmake/, CMakeLists.txt, CMakePresets.json   presets: pico2_w, pico_w, host
secrets.cmake    WiFi credentials, Prometheus + Pushgateway URLs (gitignored) + secrets.example.cmake
deploy/          Pushgateway compose snippet, Prometheus scrape job, alert rule examples
```

Interfaces in `core/` (implemented per platform): `Display`, `Imu`, `Clock`, `HttpClient`, `Power`, `Log`.

### Build and toolchain
- Pico SDK ≥ 2.3.0 (needs `pico_low_power`, `pico_aon_timer`), version pinned (submodule or FetchContent with a fixed tag). picolog already targets RP2350 (Pico 2): if it is on this machine, mirror its toolchain setup and conventions, and reuse its MPU6050 code where it fits.
- `PICO_BOARD=pico2_w`. Keep a `pico_w` preset building as fallback. C++17 or newer. No exceptions, no RTTI. No heap allocation after startup: fixed-size buffers.
- Logging over UART0; USB stdio only in dev builds.
- Flash via BOOTSEL/UF2 or `picotool` now; SWD + OpenOCD once the Debug Probe arrives.

### Networking (lwIP on CYW43)
- Use `pico_cyw43_arch_lwip_poll` (single-threaded, explicit `cyw43_arch_poll()` loop) unless a reason for the background variant appears. It keeps the sleep/wake sequence deterministic.
- HTTP: plain HTTP only. The device needs GET (Prometheus) and POST/PUT (Pushgateway). lwIP's `http_client` app only does GET, so write one small client on the lwIP raw TCP API covering both, with fixed buffers and timeouts. Needs a project `lwipopts.h`.
- Time: lwIP SNTP app → always-on timer (`pico_aon_timer`), which keeps running through power-down. Re-sync every few hours, not on every wake. Local time via a hand-written CET/CEST rule in `core/`.
- Every network step has a timeout. WiFi is brought up only when a fetch is due and fully de-initialised afterwards.

### Prometheus access
- `GET <PROM_URL>/api/v1/query?query=<urlencoded PromQL>` → JSON: `data.result[].metric`, `.value = [ts, "string"]`.
- One request per page where possible: `{__name__=~"metric_a|metric_b"}` or a few short queries. Keep responses within the fixed buffer (target ≤ 4 kB); a truncated response is an error state, not a crash.
- JSON parsing: `jsmn` (decided), kept behind `prom::parse()`; test it on the host with recorded responses.
- **Do not invent metric names.** Discover them from the live Prometheus (`/api/v1/label/__name__/values`) and from the Tempest and planet-exporter repos if they are on this machine.
  - Planet exporter (as of Sept 2026, may have changed): `planet_altitude_degrees`, `planet_azimuth_degrees`, `planet_magnitude`, `planet_above_horizon`, `planet_next_rise_timestamp_seconds`, label `body`.
  - Tempest: read the firmware / Grafana dashboard JSON for the real names.
- Show data age; mark values stale when the sample timestamp is too old.

### Self-metrics (Pushgateway)
- The device sleeps and cannot be scraped, so it pushes: `PUT <PUSHGW_URL>/metrics/job/deskpaper/instance/<name>` with a text-format body, once per data fetch, after the queries. A failed push never blocks the display update.
- Metrics (names to be finalised, follow Prometheus naming rules): battery volts, USB present, WiFi RSSI, wake count, wake reason counts, last fetch duration, boot-to-refresh duration, error counters, firmware build info, and `deskpaper_last_push_timestamp_seconds`.
- Pushgateway keeps the last pushed values forever. A dead device therefore looks alive unless you look at the push timestamp: alert on `time() - deskpaper_last_push_timestamp_seconds`, and on low battery.
- Server side, delivered in `deploy/` for Arno to apply (ask first): Pushgateway service, Prometheus scrape job with `honor_labels: true`, two example alert rules.
- The encoder for the text format lives in `core/` and is unit-tested on the host.

### Drawing
- Own 1-bit `Canvas` in `core/`: pixel, line, rect, fill, bitmap blit, text, 0/90/180/270° rotation. No dependency on Waveshare's GUI code.
- Fonts as `const` bitmap arrays generated at build time from a TTF by a small script (one text font, one large digit font).
- The same code renders to the panel and to PNG in the simulator.

### Wake loop

```
boot (cold start | wake by timer: minute tick or 5-minute fetch | wake by IMU interrupt)
  → read wake reason; load retained state, validate checksum (cold start if invalid)
  → init peripherals
  → read accel → classify orientation → select page
  → data older than interval, or refresh forced?
        yes → read VSYS → WiFi up → SNTP if due → queries → push self-metrics → WiFi down
  → render into frame buffer
  → frame identical to last one? → skip refresh
  → partial refresh; full refresh on page change and every N partials
  → display sleep → save retained state → arm timer + IMU wake pin → power down
```

Rules:
- Any failure renders a visible state (stale marker, error line); never a blank or frozen-looking screen without a hint.
- Dev build: no sleep (plain delay), verbose log.
- Minute tick: only while the Overview page is showing; no WiFi, partial refresh of the time area, full refresh every 30 partials. On other pages the device wakes only for the 5-minute fetch and on movement.
- Low battery: draw a clear "battery low" frame once, then stop refreshing.
- Sleep strategy v1: **RP2350 P-state, wake by always-on timer or the IMU pin, reset-on-wake**. The whole cycle must therefore be fast from a cold start; measure boot-to-refresh time in ms.
- If the P-state cannot be made reliable: fall back to sleep mode (higher current, state stays in RAM) and report the runtime impact.

### Pages (set confirmed; content details agreed on the simulator PNGs)
1. **Overview** — time, date, weekday, one-line status (rack temp, planets visible), battery.
2. **Rack (Tempest)** — temperature, humidity, fan duty/RPM, alert state.
3. **Sky** — bodies above the horizon now: altitude, azimuth, magnitude; next rise.
4. **Hosts** — `up` per target, CPU temp, load for the Pis.
5. **Debug** — IP, SSID, RSSI, battery V/%, USB present, uptime, wake count and last wake reason, last fetch duration (ms), last error, free RAM/stack headroom, firmware git hash + build date, raw accel vector.

Each page: a list of queries, a `fill(data)` step, and `render(Canvas&, data)`. Landscape and portrait layouts where the orientation mapping needs them.

### Interaction (MPU6050)
Orientation → page, content always drawn upright:

| Device orientation | Page |
|---|---|
| Landscape, upright | Overview |
| Landscape, upside down | Rack |
| Portrait, left edge down | Sky |
| Portrait, right edge down | Hosts |
| Flat, face up | Debug |
| Flat, face down | Do-not-disturb: no refresh, longest sleep |

- Classify by dominant gravity axis (> ~0.8 g) with hysteresis and a short stability window (~300–500 ms) so wobble does not flip pages.
- Shake (peak without orientation change) = refresh now.
- Mapping is a table in one config header. Six orientations confirmed by Arno.

## 6. Phases

Each phase ends with: host tests green, firmware builds, docs updated, local commit. Stop and report at the end of each phase.

**Phase 0 — Clarify and scaffold**
- Ask Arno the items still open in §2 (O1–O2) in one batch. Everything else in §2 is decided; do not re-ask.
- Look for picolog, Tempest and planet-exporter repos on this machine; reuse conventions and code.
- Repo skeleton, CMake presets (`pico2_w`, `pico_w`, `host`), pinned SDK, `CLAUDE.md` (context, decisions, build/flash/test commands), `.gitignore`, `docs/decisions.md`.
- Done when: all presets build an empty app, and §2 has no open items left except ones Arno explicitly defers.

**Phase 1 — Core + simulator, no hardware**
- `Canvas`, fonts, UI helpers, all five pages, both orientations.
- Prometheus parser (`jsmn`), URL encoding, CET/CEST, orientation classifier, self-metrics encoder — with unit tests.
- Simulator renders every page from fixture JSON to PNG, incl. edge cases (stale, missing series, long names, error, low battery).
- Done when: Arno has reviewed the PNGs and the layouts are agreed.

**Phase 2 — Display bring-up + sleep spike (hardware, USB power)**
- Check the module's switches/connector against the manual, wire it, and run the unmodified Waveshare C demo once to prove wiring and panel variant (demo is not added to the repo).
- Own `Display` implementation, written fresh: full refresh, partial refresh, panel sleep, rotation; partial counter with forced periodic full refresh.
- Low-power spike, separate small firmware, once the Debug Probe is there: enter P-state; wake by timer; wake by GPIO; retained-state round trip; WiFi init → deinit → power down → wake → init, 50 cycles. Arno measures current in each state (probe and USB unplugged while measuring).
- Done when: a Phase 1 page shows on the panel, and spike results + currents are in `docs/`. The display part does not wait for the probe; the spike may slip behind Phase 3.

**Phase 3 — Network and real data**
- WiFi with timeouts, SNTP, HTTP client (GET + POST), metric discovery, real queries per page.
- Self-metrics push; `deploy/` files for Pushgateway, scrape job and alerts; Arno applies them.
- Failure modes: no WiFi, DNS failure, Prometheus down, Pushgateway down, empty result, oversized response, slow response.
- Done when: all data pages show live values, the device's own metrics are visible in Prometheus, and each failure mode shows a sensible screen.

**Phase 4 — IMU**
- MPU6050 driver (accel read, motion interrupt, low-power config), orientation on the device, page switching, shake-to-refresh.
- Spike: motion interrupt in low-power cycle mode vs. accel-only normal mode; choose by measurement.
- Done when: turning the device switches pages reliably, with no false flips while it sits on the desk.

**Phase 5 — Battery**
- Wire charger board, diode and 18650 holder (§4). Calibrate the diode offset. VSYS reading, USB detect, battery icon, low-battery behaviour. Measure the battery board's own standing current.
- Full sleep loop on battery; record currents per state in `docs/power-measurements.md`; replace the estimate in §3; tune intervals.
- Done when: 48 h unattended on battery without a hang, and a measured runtime projection exists.

**Phase 6 — Polish**
- README, wiring SVG, build checklist, troubleshooting.
- Optional: sparklines via `query_range` (≤ ~60 points); a Grafana panel for the device's own metrics.

## 7. Enclosure constraints (for later, 3D printed)
- Must stand stably on all four edges and lie flat on both faces if the orientation mapping in §5 is kept.
- IMU mounted rigidly, axes aligned with the display.
- Room for an 18650 in a holder (about 21 × 77 mm footprint, 20+ mm thick) — the case will be noticeably thicker than the display. Keep the weight low and centred so it stands on every edge.
- USB-C charging port reachable from outside; the Pico's micro-USB may stay inside (or get a service opening). Polarity marking next to the cell.
- Cell held without pressure points; keep it away from sun-heated surfaces.

## 8. Decision log

| # | Decision | Outcome |
|---|---|---|
| D1 | Battery board and cell | TP4056-type USB-C charger + protection board, one 18650 in a holder |
| D2 | JSON library | `jsmn` |
| D3 | Clock | Minute tick on the Overview page, partial refresh, full refresh every 30 partials |
| D4 | Data refresh interval on battery | 5 minutes |
| D5 | Orientation → page mapping | Six orientations, table in §5 |
| D6 | Display driver code | Written fresh; Waveshare demo as reference only |
| D7 | Device self-metrics | Yes, in v1, via Pushgateway |
| D8 | Board | Pico 2 W (Pico W as fallback preset) |
| D9 | Language | C++ / Pico SDK |
| D10 | Prometheus transport | Plain HTTP, no auth |
| D11 | Pages | All five |

## 9. Working agreement
- Commit locally in small steps; Arno pushes himself. Never commit secrets.
- Ask before assuming anything about hardware, hostnames, or metric names. State assumptions explicitly.
- Measure instead of trusting forum numbers; write results into `docs/`.
- Arno handles hardware and current measurements. If the Pico is connected to the machine Claude Code runs on, flash with `picotool`/SWD and read the UART log; the panel itself can only be checked by Arno or via the simulator.
- Keep it simple: no RTOS, no frameworks, unless a concrete need appears.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Minute tick causes ghosting or wears on the panel (more refreshes than Waveshare advises) | Tune full-refresh cadence; fall back to time-with-data if it looks bad |
| Pushgateway shows stale values as if live | Push timestamp metric + alert on its age |
| P-state entry/wake unreliable (new SDK library, reported bugs and wake glitches) | Phase 2 spike before anything depends on it; pin the SDK version; fallback: sleep mode, or hard power gating with a timer board |
| Pico 2 W draws much more in P-state than the plain Pico 2 figures | Measure early; check CYW43 shutdown and pin states; report runtime impact |
| Retained state lost or corrupt after wake | Checksum + clean cold-start path |
| VSYS reading interferes with WiFi | Read before WiFi init; fallback external divider on ADC0 |
| Cell inserted backwards | Polarity marking; consider a series P-MOSFET or polyfuse if Arno wants protection |
| Charger board does not charge from USB-C chargers (missing CC resistors) | Buy a board with CC resistors, or use an A-to-C cable |
| IMU interrupt cannot wake the Pico | Short timer ticks that poll a latched interrupt |
| Response larger than the buffer | Narrow queries; truncated = error state |
| Ghosting on the panel | Periodic full refresh; full refresh on page change |

## References
- Waveshare 2.66" manual: https://www.waveshare.com/wiki/2.66inch_e-Paper_Module_Manual
- Waveshare Pico e-paper code: https://github.com/waveshareteam/Pico_ePaper_Code
- Pico SDK: https://github.com/raspberrypi/pico-sdk — low-power API and current table (`pico_low_power`, `pico_aon_timer`): https://www.raspberrypi.com/documentation/pico-sdk/high_level.html
- Pico 2 W low-power field report (Nov 2026): https://drjonea.co.uk/2026/11/03/pico-2-w-low-power-dormant-mode-3-5ma-sdk-bugs/
- Pico 2 W P-state with timer/GPIO wake (forum): https://forums.raspberrypi.com/viewtopic.php?t=391548
- Debug Probe docs: https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html
- pico-extras (`pico_sleep`, older API, RP2040 fallback): https://github.com/raspberrypi/pico-extras
- Pico examples (WiFi, NTP, `adc/read_vsys`): https://github.com/raspberrypi/pico-examples
- Connecting to the Internet with Pico W: https://datasheets.raspberrypi.com/picow/connecting-to-the-internet-with-pico-w.pdf
- Pushgateway: https://github.com/prometheus/pushgateway — when to use it: https://prometheus.io/docs/practices/pushing/
- Prometheus HTTP API: https://prometheus.io/docs/prometheus/latest/querying/api/
