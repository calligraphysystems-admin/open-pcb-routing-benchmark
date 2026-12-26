# Open PCB Routing Benchmark (`25 / 25` Verified Post-Zone-Fill Proof Wall)

[![Proof Wall](https://img.shields.io/badge/Verified_Proof_Wall-25_Boards_(14x_4L_%2B_11x_2L)-10b981?style=for-the-badge)](https://calligraphyeda.com/benchmarks)
[![Poured Planes](https://img.shields.io/badge/Poured_Copper_Planes-9_Verified-38bdf8?style=for-the-badge)](https://calligraphyeda.com/benchmarks)
[![KiCad DRC](https://img.shields.io/badge/kicad--cli_pcb_drc-0_Opens_%2F_0_Errors-10b981?style=for-the-badge)](verify_drc_zero.py)
[![License: MIT](https://img.shields.io/badge/Repo_License-MIT-green?style=for-the-badge)](LICENSE)

**Downloadable, locally auditable KiCad 8/9/10 reference boards verified to `0` unconnected items and `0` native KiCad copper DRC errors after pressing `B` (fresh zone refill).**

Every board in this repository ships as a clean `45-degree` octilinear `.kicad_pcb` (`0` copper arcs) alongside its companion `.kicad_pro` file inside `verified_proofs/`. Open any board in KiCad 8, 9, or 10, press `B` to refill zones, and run `verify_drc_zero.py --all` yourself instead of trusting screenshots.

---

## Quick Verification (`verify_drc_zero.py --all`)

```bash
git clone https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark.git
cd open-pcb-routing-benchmark
python3 verify_drc_zero.py --all
```

Each board passes only when a fresh `pcbnew.ZONE_FILLER` refill followed by native `XDG_DATA_HOME=/tmp kicad-cli pcb drc --severity-all` reports:

- **`0` unconnected items** (`100.0%` geometric net completion)
- **`0` native KiCad copper DRC errors** (clearances, track widths, shorting items, annular rings, hole-to-hole, and rule-area keepouts)
- **`0.00000 mm` footprint drift** on placed input boards (`<= 0.00007 mm` across round-trip import/export)
- **`45-degree` octilinear copper** (`0` copper arcs; standard native KiCad teardrops supported where enabled)
- **Zero proprietary metadata** (public files scrubbed of internal paths, solver notes, and third-party project IP)

---

## Why Partial Routing (`87%-97%`) Fails Hardware Engineers

A layout that stops at `94%` routed with a handful of post-zone-refill clearance violations still forces you to spend an evening ripping up congested pin throats by hand. Zero DRC is the baseline floor for manufacturability, never a substitute for sound signal integrity, EMC layout, or bench testing, which is why every downloadable archive here includes full copper layers, inner planes, and project rules for line-by-line inspection.

---

## `25` Verified Open-Source Proof Boards (`14 x 4L`, `11 x 2L`, `9` Poured, `5/6` Easyduino Public)

> **Honest Disclosure:** Five of six Easyduino 4L boards are published today (`5/6`). The 6th Easyduino board is held back from the public Proof Wall until its copper visual QA meets the same bar as the rest of the suite.

### Four-Layer Boards (`14` Total, `7` Poured)

| # | Slug | Board | Pads | Zones | Tracks | Vias | Opens | DRC | Download |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| 1 | `dsp_adau1452_audio` | ADAU1452 SigmaDSP Audio Processor | `973` | `0` | `2,873` | `433` | `0` | `0` | [`.zip`](verified_proofs/dsp_adau1452_audio.zip) |
| 2 | `dac_adau1966_4l` | ADAU1966 16-Channel Studio Audio DAC | `833` | `0` | `2,199` | `356` | `0` | `0` | [`.zip`](verified_proofs/dac_adau1966_4l.zip) |
| 3 | `pocketbone_4l_sbc` | PocketBone BeagleBone Linux SBC | `611` | `0` | `1,043` | `156` | `0` | `0` | [`.zip`](verified_proofs/pocketbone_4l_sbc.zip) |
| 4 | `openhardware_exg_shield_4l` | OpenHardwareExG Shield (Biopotential) | `548` | `0` | `1,553` | `327` | `0` | `0` | [`.zip`](verified_proofs/openhardware_exg_shield_4l.zip) |
| 5 | `4l_split_plane_471pad` | 4L Split-Plane Mixed-Signal | `471` | `5` | `1,109` | `208` | `0` | `0` | [`.zip`](verified_proofs/4l_split_plane_471pad.zip) |
| 6 | `easyduino_rp2040_4l` | Easyduino RP2040 (Multi-Layer Zones) | `245` | `7` | `776` | `134` | `0` | `0` | [`.zip`](verified_proofs/easyduino_rp2040_4l.zip) |
| 7 | `easyduino_esp32_4l` | Easyduino ESP32 (All-Pour) | `201` | `6` | `439` | `69` | `0` | `0` | [`.zip`](verified_proofs/easyduino_esp32_4l.zip) |
| 8 | `marine_relay_4l_inner_gnd` | Marine Relay Controller (Solid Inner Plane) | `200` | `2` | `475` | `38` | `0` | `0` | [`.zip`](verified_proofs/marine_relay_4l_inner_gnd.zip) |
| 9 | `hex_display_4l` | 4-Digit Hex Display Driver | `188` | `0` | `699` | `139` | `0` | `0` | [`.zip`](verified_proofs/hex_display_4l.zip) |
| 10 | `easyduino_atmega_nano_4l` | Easyduino ATmega Nano (Multi-Layer Zones) | `187` | `3` | `613` | `83` | `0` | `0` | [`.zip`](verified_proofs/easyduino_atmega_nano_4l.zip) |
| 11 | `easyduino_atmega_4l` | Easyduino ATmega (9 Copper Zones) | `186` | `9` | `578` | `139` | `0` | `0` | [`.zip`](verified_proofs/easyduino_atmega_4l.zip) |
| 12 | `easyduino_stm32f103_4l` | Easyduino STM32F103 (Multi-Layer Zones) | `169` | `6` | `745` | `130` | `0` | `0` | [`.zip`](verified_proofs/easyduino_stm32f103_4l.zip) |
| 13 | `chirp_sensor_4l` | Chirp Soil Moisture Sensor | `162` | `0` | `469` | `61` | `0` | `0` | [`.zip`](verified_proofs/chirp_sensor_4l.zip) |
| 14 | `boatcontrol_no30a_4l` | BoatControl NonLatching NO30A (4L Power) | `200` | `0` | `337` | `39` | `0` | `0` | [`.zip`](verified_proofs/boatcontrol_no30a_4l.zip) |

### Two-Layer Boards (`11` Total, `2` Poured)

| # | Slug | Board | Pads | Zones | Tracks | Vias | Opens | DRC | Download |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| 15 | `poepi_pizero_poe` | PoEPi Raspberry Pi Zero PoE HAT | `341` | `0` | `1,247` | `210` | `0` | `0` | [`.zip`](verified_proofs/poepi_pizero_poe.zip) |
| 16 | `led_wordclock_2l` | LED Wordclock Matrix | `277` | `0` | `1,187` | `227` | `0` | `0` | [`.zip`](verified_proofs/led_wordclock_2l.zip) |
| 17 | `usb_dac_audio` | USB Audio DAC | `273` | `0` | `1,022` | `161` | `0` | `0` | [`.zip`](verified_proofs/usb_dac_audio.zip) |
| 18 | `dsky_alarm_panel` | DSKY Alarm Panel Replica | `253` | `0` | `1,448` | `258` | `0` | `0` | [`.zip`](verified_proofs/dsky_alarm_panel.zip) |
| 19 | `antdroid_2l` | AntDroid Robotics Board | `250` | `0` | `663` | `63` | `0` | `0` | [`.zip`](verified_proofs/antdroid_2l.zip) |
| 20 | `libresolar_data_manager_2l` | LibreSolar Data Manager (Telemetry) | `227` | `0` | `683` | `123` | `0` | `0` | [`.zip`](verified_proofs/libresolar_data_manager_2l.zip) |
| 21 | `flash_programmer_2l` | USB Flash Programmer | `223` | `0` | `1,049` | `219` | `0` | `0` | [`.zip`](verified_proofs/flash_programmer_2l.zip) |
| 22 | `minievse_2l` | MiniEVSE EV Charger Controller | `195` | `0` | `361` | `17` | `0` | `0` | [`.zip`](verified_proofs/minievse_2l.zip) |
| 23 | `trouting_2l_poured` | TommyHolt T-Routing Test Board | `135` | `1` | `359` | `45` | `0` | `0` | [`.zip`](verified_proofs/trouting_2l_poured.zip) |
| 24 | `canadapter_2l` | CAN Bus Adapter | `110` | `0` | `409` | `66` | `0` | `0` | [`.zip`](verified_proofs/canadapter_2l.zip) |
| 25 | `mars_rover_2l_poured` | Cardiff Mars Rover Controller | `110` | `1` | `266` | `58` | `0` | `0` | [`.zip`](verified_proofs/mars_rover_2l_poured.zip) |

Browse interactive side-by-side renders (`25 / 25` unified `1920x1080` studio 3D heroes + 2x vector copper previews) and the JSON manifest at **[calligraphyeda.com/benchmarks](https://calligraphyeda.com/benchmarks)** (`verified_proofs/manifest.json`).

---

## Upstream Open-Hardware Licenses & Attribution

Every proof board carries upstream attribution and license metadata. Code, scripts, and tooling in this repository are MIT licensed; individual open-hardware PCB proofs retain their original hardware licenses below:

| Proof Board(s) | Upstream Source | Hardware License |
| :--- | :--- | :--- |
| `boatcontrol_no30a_4l` (`marine_relay_4l_inner_gnd`) | `antevens/boatcontrol` (`NonLatchingNO30A`) | `Solderpad Hardware License v2.1` |
| `openhardware_exg_shield_4l` | `OpenElectronicsLab/OpenHardwareExG_Shield` | `CERN OHL v1.2` |
| `libresolar_data_manager_2l` | `LibreSolar/data-manager` | `CC-BY-SA-4.0` |
| `dsp_adau1452_audio` | `ohdsp/DSP-ADAU1452` (Copyright Paul Janicki 2025) | `TAPR OHL v1.0` |
| `easyduino_rp2040_4l`, `easyduino_esp32_4l`, `easyduino_atmega_nano_4l`, `easyduino_atmega_4l`, `easyduino_stm32f103_4l` (`5/6` public) | `Hanqaqa/Easyduino` (via `schematik-engineering/Easyduino`) | `CERN-OHL-P-2.0` |
| Other community reference boards (`dac_adau1966_4l`, `pocketbone_4l_sbc`, `trouting_2l_poured`, `mars_rover_2l_poured`, `poepi_pizero_poe`, `chirp_sensor_4l`, `usb_dac_audio`, `dsky_alarm_panel`, `flash_programmer_2l`, etc.) | See `source_note` in `verified_proofs/manifest.json` | Original upstream repository licenses |

Upstream maintainers who want an attribution updated or a file removed can email `support@calligraphyeda.com` and we will act promptly.

---

## Free Zero-Login Browser EE Calculators (`6 / 6` Live)

Zero login, zero tracking, direct `.kicad_pro` / `.kicad_dru` export where applicable:

| # | Calculator | Status | What It Sizes |
| :-: | :--- | :---: | :--- |
| 1 | [Impedance & Differential Pair](https://calligraphyeda.com/tools/impedance-diffpair) | **Live** | Microstrip/stripline `Z0` (50 Ohm) and edge-coupled `Zdiff` (90/100 Ohm) |
| 2 | [IPC-2152 Trace & IPC-7093 Thermal Via](https://calligraphyeda.com/tools/ipc2152-trace-via) | **Live** | DC trace width vs. temperature rise and QFN exposed-pad thermal via arrays |
| 3 | [BGA Escape & Dogbone Fanout](https://calligraphyeda.com/tools/bga-escape-fanout) | **Live** | Via-in-pad and dogbone pitch clearance checks (`0.40-1.27 mm`) |
| 4 | [PDN Target Impedance & Decoupling](https://calligraphyeda.com/tools/decoupling-pdn) | **Live** | Target impedance curves and decoupling Bode response |
| 5 | [Via-Stitching Fence & Return Path](https://calligraphyeda.com/tools/via-stitching-return) | **Live** | Return-via spacing and loop inductance screening |
| 6 | [IPC-2221B Creepage & Clearance](https://calligraphyeda.com/tools/creepage-clearance-ipc2221) | **Live** | High-voltage spacing baselines by working voltage and pollution degree |

---

## Interactive Hardware Explainers (`4 / 4` Live)

| # | Interactive Explainer | Status | Topic |
| :-: | :--- | :---: | :--- |
| 1 | [6-Stage Verification Pipeline](https://calligraphyeda.com/guides/pipeline-explainer) | **Live** | End-to-end KiCad 8/9/10 pre-flight, rule binding, routing, zone refill, and DRC checks |
| 2 | [4L Return-Path & Split-Plane Cutaway](https://calligraphyeda.com/guides/4l-return-path-explainer) | **Live** | Reference-plane continuity across layer transitions and split planes |
| 3 | [KiCad Press `B` Zone Refill Bench](https://calligraphyeda.com/guides/press-b-drc-explainer) | **Live** | Why clearance and thermal errors appear only after refilling copper zones |
| 4 | [BGA Escape & Layer-Fanout Cutaway](https://calligraphyeda.com/guides/bga-fanout-explainer) | **Live** | Outer/inner breakout channels across stacked copper layers |

---

## Agent & KiCad Ecosystem Integrations

- **[`vibe-hardware-mcp`](https://github.com/calligraphysystems/vibe-hardware-mcp) (MIT):** Connect **Claude Code**, **Cursor**, **Claude Desktop**, or **Google Antigravity** to `https://calligraphyeda.com/api/v1/mcp` over Streamable HTTP JSON-RPC 2.0 (`18` public tools, `19` authenticated with per-job vault purge):

```bash
claude mcp add --transport http calligraphy-eda https://calligraphyeda.com/api/v1/mcp
```

  Full setup guide: [calligraphyeda.com/guides/mcp-pcb-routing-agents](https://calligraphyeda.com/guides/mcp-pcb-routing-agents)

- **[`calligraphy-kicad-plugin`](https://github.com/calligraphysystems/calligraphy-kicad-plugin) (MIT, `v1.3.0`):** Official KiCad Action Plugin with dual-path KiCad IPC API (`kipy`) for KiCad 9/10/11 and legacy SWIG support for KiCad 8/9/10, timestamped `.kicad_pcb.backup_*` safety copies, and `File -> Revert` friendly output.
- **[`rigol-ds1202-mcp`](https://github.com/calligraphysystems/rigol-ds1202-mcp) (MIT):** Hardware bench companion MCP server for capturing oscilloscope waveforms during board bring-up.

---

## Try Your Own Board (Honest Scope, Privacy & `$0` Failure Guarantee)

1. Drop a `.kicad_pcb` or project `.zip` (with `.kicad_pro` and `.kicad_dru` preserved verbatim) at **[calligraphyeda.com](https://calligraphyeda.com)**.
2. **Supported Self-Serve Scope:** **KiCad 8, 9, and 10** live (`KiCad 11` schema round-trip verified in CI ahead of GA); `2L` and `4L` through-via boards up to `600` pads; `45-degree` octilinear copper (`0` copper arcs); `0.00000 mm` drift on placed components. `6L+` HDI sits in the Phase 2 waitlist queue. Pre-route and lock discrete chip-down RF front-ends, high-speed DDR buses, and mains creepage nets in KiCad before running.
3. **Pricing & Guarantee:** **`$0` charged if a board fails to close** to `0` opens and `0` native KiCad copper DRC errors after zone refill.
   - **`OPENHW`:** **`$0.00`** for qualifying open-source `2L` boards (`<= 250` pads, public repo URL).
   - **Copper Co-Processor:** **`$3`** (`2L <= 250p`) / **`$9`** (`4L <= 300p` or Dense `2L <= 600p`) / **`$29`** (`4L 301-600p` + 3D nodal IR-drop).
   - **Turnkey Fab Bundles:** **`$49`** (`2L`) / **`$149`** (`4L`) including Gerber X2, Excellon drills, IPC-D-356A, BOM/CPL, and 30-day ECO re-spins.
4. **IP Purged & Zero Training:** Customer boards run inside isolated single-job cloud workspaces with zero model training, automatic purge on download / 24h TTL, and optional immediate manual erasure (`calligraphy_purge_job_vault`) returning a SHA-256 deletion receipt. Dedicated single-tenant cloud enclaves are available for teams requiring strict isolation.

---

## License

MIT License for benchmark scripts, documentation, and tooling - Copyright (c) 2026 Calligraphy Systems LLC ([calligraphyeda.com](https://calligraphyeda.com)). Individual open-hardware PCB proofs inside `verified_proofs/` remain under their original upstream licenses listed above.
