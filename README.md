# Open-Source PCB Routing Torture Benchmark (`55 / 55` Boards at `100.0%` Completion & `0` Native KiCad DRC)

[![Live Benchmark Gallery](https://img.shields.io/badge/Interactive_Gallery-calligraphyeda.com-00e5ff?style=for-the-badge)](https://calligraphyeda.com)
[![PCBench Tier T](https://img.shields.io/badge/PCBench_Tier_T-20_%2F_20_(100%25_%2B_0_DRC)-00e676?style=for-the-badge)](https://calligraphyeda.com/benchmarks)
[![Verification Gate](https://img.shields.io/badge/kicad--cli_pcb_drc-0_Violations-00e676?style=for-the-badge)](verify_drc_zero.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

![20/20 PCBench Tier T Challenge Suite - 100.0% Routed & 0 KiCad 9 DRC Violations](assets/tier_t_20_of_20_0drc_sweep_card.png)

## Why Partial Autorouting (`87%-97%`) Fails Hardware Engineers

Every hardware engineer who has tried traditional maze autorouters (`Freerouting`, legacy push-and-shove scripts, or pure LLM coordinate generators) knows the trap:

- A router that reaches **`94%` net completion** with **`45` DRC clearance violations** has not solved your board - it has boxed in the hardest 6% of nets (`0.40 mm-0.50 mm` fine-pitch QFP/QFN/BGA pins, off-axis rotated connectors, and split return planes) so badly that ripping up and fixing the remaining airwires by hand takes longer than routing from scratch.
- **Our Benchmark Standard (`Strict 100.0% + 0 DRC`)**: A PCB routing engine only passes a board when native **`kicad-cli pcb drc --severity-all`** (after fresh copper zone refill via `pcbnew.ZONE_FILLER`) reports:
  - **`0` Unconnected Items (`100.0%` geometric net completion)**
  - **`0` Copper DRC Violations (clearances, track widths, annular rings, hole-to-hole, and rule-area keepouts)**
  - **`<= 0.00007 mm` Footprint & Specctra Round-Trip Coordinate Drift**

---

## Download & Verify 25 Real Routed KiCad Boards Yourself (`0` Airwires, `0` Copper DRC After Pressing `B`)

Do not trust screenshots alone. Download any of the **25 freshly zone-filled, clean `45-degree` octilinear KiCad proof bundles** below (`14` 4-layer + `11` 2-layer; each passed our 4-Gate check: strict native KiCad DRC post-`B`, `45-deg` octilinear craft audit, OPSEC scrub, and Principal-EE visual inspection of both copper and 3D renders). Each `.zip` includes the routed `.kicad_pcb` and its exact companion `.kicad_pro` design rules. Machine-readable catalog: [`verified_proofs/manifest.json`](verified_proofs/manifest.json).

| # | Copper Preview | Proof Bundle | Layers | Pads | Zones | Tracks | Vias | Post-`B` DRC | Download |
| :-: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | <img src="verified_proofs/dsp_adau1452_audio/dsp_adau1452_audio_copper.png" width="140" alt="ADAU1452 SigmaDSP Audio Processor copper"> | **`dsp_adau1452_audio`**<br>ADAU1452 SigmaDSP Audio Processor | `4L` | `973` | `0` | `2,873` | `433` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/dsp_adau1452_audio.zip) / [folder](verified_proofs/dsp_adau1452_audio/) |
| 2 | <img src="verified_proofs/dac_adau1966_4l/dac_adau1966_4l_copper.png" width="140" alt="ADAU1966 16-Channel Studio Audio DAC copper"> | **`dac_adau1966_4l`**<br>ADAU1966 16-Channel Studio Audio DAC | `4L` | `833` | `0` | `2,199` | `356` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/dac_adau1966_4l.zip) / [folder](verified_proofs/dac_adau1966_4l/) |
| 3 | <img src="verified_proofs/pocketbone_4l_sbc/pocketbone_4l_sbc_copper.png" width="140" alt="PocketBone BeagleBone Linux SBC (4L, 611 Pads) copper"> | **`pocketbone_4l_sbc`**<br>PocketBone BeagleBone Linux SBC (4L, 611 Pads) | `4L` | `611` | `0` | `1,043` | `156` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/pocketbone_4l_sbc.zip) / [folder](verified_proofs/pocketbone_4l_sbc/) |
| 4 | <img src="verified_proofs/openhardware_exg_shield_4l/openhardware_exg_shield_4l_copper.png" width="140" alt="OpenHardwareExG Shield (4L Biopotential) copper"> | **`openhardware_exg_shield_4l`**<br>OpenHardwareExG Shield (4L Biopotential) | `4L` | `548` | `0` | `1,553` | `327` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/openhardware_exg_shield_4l.zip) / [folder](verified_proofs/openhardware_exg_shield_4l/) |
| 5 | <img src="verified_proofs/4l_split_plane_471pad/4l_split_plane_471pad_copper.png" width="140" alt="4L Split-Plane Mixed-Signal (471 Pads) copper"> | **`4l_split_plane_471pad`**<br>4L Split-Plane Mixed-Signal (471 Pads) | `4L` | `471` | `5` | `1,109` | `208` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/4l_split_plane_471pad.zip) / [folder](verified_proofs/4l_split_plane_471pad/) |
| 6 | <img src="verified_proofs/easyduino_rp2040_4l/easyduino_rp2040_4l_copper.png" width="140" alt="Easyduino RP2040 (4L Multi-Layer Zones) copper"> | **`easyduino_rp2040_4l`**<br>Easyduino RP2040 (4L Multi-Layer Zones) | `4L` | `245` | `7` | `776` | `134` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_rp2040_4l.zip) / [folder](verified_proofs/easyduino_rp2040_4l/) |
| 7 | <img src="verified_proofs/easyduino_esp32_4l/easyduino_esp32_4l_copper.png" width="140" alt="Easyduino ESP32 (4L All-Pour) copper"> | **`easyduino_esp32_4l`**<br>Easyduino ESP32 (4L All-Pour) | `4L` | `201` | `6` | `439` | `69` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_esp32_4l.zip) / [folder](verified_proofs/easyduino_esp32_4l/) |
| 8 | <img src="verified_proofs/marine_relay_4l_inner_gnd/marine_relay_4l_inner_gnd_copper.png" width="140" alt="Marine Relay Controller (4L Solid Inner Plane) copper"> | **`marine_relay_4l_inner_gnd`**<br>Marine Relay Controller (4L Solid Inner Plane) | `4L` | `200` | `2` | `475` | `38` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/marine_relay_4l_inner_gnd.zip) / [folder](verified_proofs/marine_relay_4l_inner_gnd/) |
| 9 | <img src="verified_proofs/boatcontrol_no30a_4l/boatcontrol_no30a_4l_copper.png" width="140" alt="Boatcontrol NonLatchingNO30A (4L Power) copper"> | **`boatcontrol_no30a_4l`**<br>Boatcontrol NonLatchingNO30A (4L Power) | `4L` | `200` | `0` | `337` | `39` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/boatcontrol_no30a_4l.zip) / [folder](verified_proofs/boatcontrol_no30a_4l/) |
| 10 | <img src="verified_proofs/hex_display_4l/hex_display_4l_copper.png" width="140" alt="4-Digit Hex Display Driver (4L) copper"> | **`hex_display_4l`**<br>4-Digit Hex Display Driver (4L) | `4L` | `188` | `0` | `699` | `139` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/hex_display_4l.zip) / [folder](verified_proofs/hex_display_4l/) |
| 11 | <img src="verified_proofs/easyduino_atmega_nano_4l/easyduino_atmega_nano_4l_copper.png" width="140" alt="Easyduino ATmega Nano (4L Multi-Layer Zones) copper"> | **`easyduino_atmega_nano_4l`**<br>Easyduino ATmega Nano (4L Multi-Layer Zones) | `4L` | `187` | `3` | `613` | `83` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_atmega_nano_4l.zip) / [folder](verified_proofs/easyduino_atmega_nano_4l/) |
| 12 | <img src="verified_proofs/easyduino_atmega_4l/easyduino_atmega_4l_copper.png" width="140" alt="Easyduino ATmega (4L, 9 Copper Zones) copper"> | **`easyduino_atmega_4l`**<br>Easyduino ATmega (4L, 9 Copper Zones) | `4L` | `186` | `9` | `578` | `139` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_atmega_4l.zip) / [folder](verified_proofs/easyduino_atmega_4l/) |
| 13 | <img src="verified_proofs/easyduino_stm32f103_4l/easyduino_stm32f103_4l_copper.png" width="140" alt="Easyduino STM32F103 (4L Multi-Layer Zones) copper"> | **`easyduino_stm32f103_4l`**<br>Easyduino STM32F103 (4L Multi-Layer Zones) | `4L` | `169` | `6` | `745` | `130` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_stm32f103_4l.zip) / [folder](verified_proofs/easyduino_stm32f103_4l/) |
| 14 | <img src="verified_proofs/chirp_sensor_4l/chirp_sensor_4l_copper.png" width="140" alt="Chirp Soil Moisture Sensor (4L) copper"> | **`chirp_sensor_4l`**<br>Chirp Soil Moisture Sensor (4L) | `4L` | `162` | `0` | `469` | `61` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/chirp_sensor_4l.zip) / [folder](verified_proofs/chirp_sensor_4l/) |
| 15 | <img src="verified_proofs/poepi_pizero_poe/poepi_pizero_poe_copper.png" width="140" alt="PoEPi Raspberry Pi Zero PoE HAT copper"> | **`poepi_pizero_poe`**<br>PoEPi Raspberry Pi Zero PoE HAT | `2L` | `341` | `0` | `1,247` | `210` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/poepi_pizero_poe.zip) / [folder](verified_proofs/poepi_pizero_poe/) |
| 16 | <img src="verified_proofs/led_wordclock_2l/led_wordclock_2l_copper.png" width="140" alt="LED Wordclock Matrix (2L) copper"> | **`led_wordclock_2l`**<br>LED Wordclock Matrix (2L) | `2L` | `277` | `0` | `1,187` | `227` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/led_wordclock_2l.zip) / [folder](verified_proofs/led_wordclock_2l/) |
| 17 | <img src="verified_proofs/usb_dac_audio/usb_dac_audio_copper.png" width="140" alt="USB Audio DAC copper"> | **`usb_dac_audio`**<br>USB Audio DAC | `2L` | `273` | `0` | `1,022` | `161` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/usb_dac_audio.zip) / [folder](verified_proofs/usb_dac_audio/) |
| 18 | <img src="verified_proofs/dsky_alarm_panel/dsky_alarm_panel_copper.png" width="140" alt="DSKY Alarm Panel Replica copper"> | **`dsky_alarm_panel`**<br>DSKY Alarm Panel Replica | `2L` | `253` | `0` | `1,448` | `258` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/dsky_alarm_panel.zip) / [folder](verified_proofs/dsky_alarm_panel/) |
| 19 | <img src="verified_proofs/antdroid_2l/antdroid_2l_copper.png" width="140" alt="AntDroid Robotics Board (2L) copper"> | **`antdroid_2l`**<br>AntDroid Robotics Board (2L) | `2L` | `250` | `0` | `663` | `63` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/antdroid_2l.zip) / [folder](verified_proofs/antdroid_2l/) |
| 20 | <img src="verified_proofs/libresolar_data_manager_2l/libresolar_data_manager_2l_copper.png" width="140" alt="LibreSolar Data Manager (2L Telemetry) copper"> | **`libresolar_data_manager_2l`**<br>LibreSolar Data Manager (2L Telemetry) | `2L` | `227` | `0` | `683` | `123` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/libresolar_data_manager_2l.zip) / [folder](verified_proofs/libresolar_data_manager_2l/) |
| 21 | <img src="verified_proofs/flash_programmer_2l/flash_programmer_2l_copper.png" width="140" alt="USB Flash Programmer copper"> | **`flash_programmer_2l`**<br>USB Flash Programmer | `2L` | `223` | `0` | `1,049` | `219` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/flash_programmer_2l.zip) / [folder](verified_proofs/flash_programmer_2l/) |
| 22 | <img src="verified_proofs/minievse_2l/minievse_2l_copper.png" width="140" alt="MiniEVSE EV Charger Controller (2L) copper"> | **`minievse_2l`**<br>MiniEVSE EV Charger Controller (2L) | `2L` | `195` | `0` | `361` | `17` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/minievse_2l.zip) / [folder](verified_proofs/minievse_2l/) |
| 23 | <img src="verified_proofs/trouting_2l_poured/trouting_2l_poured_copper.png" width="140" alt="TommyHolt T-Routing Test Board (2L Poured) copper"> | **`trouting_2l_poured`**<br>TommyHolt T-Routing Test Board (2L Poured) | `2L` | `135` | `1` | `359` | `45` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/trouting_2l_poured.zip) / [folder](verified_proofs/trouting_2l_poured/) |
| 24 | <img src="verified_proofs/canadapter_2l/canadapter_2l_copper.png" width="140" alt="CAN Bus Adapter (2L) copper"> | **`canadapter_2l`**<br>CAN Bus Adapter (2L) | `2L` | `110` | `0` | `409` | `66` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/canadapter_2l.zip) / [folder](verified_proofs/canadapter_2l/) |
| 25 | <img src="verified_proofs/mars_rover_2l_poured/mars_rover_2l_poured_copper.png" width="140" alt="Cardiff Mars Rover Controller (2L Poured) copper"> | **`mars_rover_2l_poured`**<br>Cardiff Mars Rover Controller (2L Poured) | `2L` | `110` | `1` | `266` | `58` | **`0` / `0`** | [`.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/mars_rover_2l_poured.zip) / [folder](verified_proofs/mars_rover_2l_poured/) |

**Verify in KiCad GUI:**
1. Download and unzip any bundle above (keep `.kicad_pcb` and `.kicad_pro` in the same folder).
2. Open the `*_routed.kicad_pcb` file in KiCad 8, 9, or 10.
3. Press **`B`** (Edit -> Fill All Zones), then open **Inspect -> Design Rules Checker** and run DRC.

**Verify all 25 boards from the command line:**
```bash
git clone https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark.git
cd open-pcb-routing-benchmark
python3 verify_drc_zero.py --all
```

---

## KiCad Engineering Teardowns & DRC Guides

Practical, reproducible guides written for KiCad 8, 9, and 10 engineers who verify copper against native DRC before ordering boards:

1. **[Why KiCad Boards Pass DRC Until You Press B](guides/kicad-press-b-zone-refill-drc.md)** - Stale zone-fill polygons, hidden ground islands, thermal-relief traps, and a copy-paste headless `pcbnew` + `kicad-cli` verification script.
2. **[Preventing `.kicad_pro` and `.kicad_dru` Rule Drift vs. Specctra `.ses` Round-Trips](guides/kicad-pro-rule-drift-vs-freerouting.md)** - Why bare `.kicad_pcb` and `.dsn`/`.ses` workflows lose custom netclass clearances and power-rail widths, and how to lock verbatim rule parity.
3. **[4-Layer KiCad Split-Plane and High-Density Escape Checklist](guides/kicad-4l-split-plane-escape-checklist.md)** - Continuous `In1.Cu` ground planes, anti-pad trenches, JLCPCB/PCBWay via annular rings, SMD via-in-pad risks, and 4 downloadable 4L proofs.

---

## Challenge: Try to Stump Our Router (`$0` Copper Proof + Free `OPENHW` Grant)

Have an unrouted KiCad 8, 9, or 10 board (`.kicad_pcb` or project `.zip` with `.kicad_pro` / `.kicad_dru`) that stalled Freerouting?

1. **Drop It into the Browser (`$0` Upfront)**: **[https://calligraphyeda.com](https://calligraphyeda.com)** (or click one of the **1-Tap Live Demo Boards** at the top of the page - even on mobile).
2. **Inspect the 350-DPI Copper Proof & 3D WebGL View**: Zoom into every fine-pitch pad entry, differential pair, and ground return transition before paying a cent.
3. **Open-Hardware & First-Board Grants**:
   - **`OPENHW` (`$0.00` Free Open-Hardware Grant)**: Working on an open-source 2L board (`<= 250` pads) with a public GitHub repo? Enter code **`OPENHW`** to unlock the full routed `.kicad_pcb` + Gerbers + IPC-D-356 + 3D HTML5 bundle for `$0.00` (no wallet required).
   - **2-Lane Co-Processor & Turnkey Pricing**: Pure copper routing via Web or MCP/`x402` starts at **`$3` (2L `<= 250` pads) / `$9` (4L `<= 300` pads) / `$29` (Dense 4L `<= 600` pads)**, or full Turnkey Fab (Gerbers, BOM, CPL & 3D Nodal Sign-Off) at **`$49` (2L) / `$149` (4L)** - `$0` unless verified to `0` opens and `0` native KiCad copper DRC violations post-zone-fill.
   - **1-Line Claude Code / Cursor MCP Co-Processor**:
     ```bash
     claude mcp add --transport http calligraphy-eda https://calligraphyeda.com/api/v1/mcp
     ```

---

## Lead Poured 4-Layer Reference-Plane Proofs (`Press B` Refill-All-Zones Verified)

| 1. 4L Dense QFN - Unbroken Solid `In1.Cu` GND & `In2.Cu` `+3V3` Planes | 2. 4L 471-Pad Mixed-Signal - Split `GND/GNDA` & `+5V/+3V3/+9V` Planes |
| :---: | :---: |
| ![4-Layer Dense QFN Solid Reference Planes 0-DRC Proof](assets/poured_4l_qfn_solid_planes_0drc.png) | ![4-Layer 471-Pad Split Planes 0-DRC Proof](assets/poured_4l_471pad_split_planes_0drc.png) |
| **Native KiCad 9 Rules:** `0.172 mm` min clearance • `0.10 mm` Default width (`0.075 mm` min) • `0.40/0.20 mm` via (`0.05 mm` annular ring)<br>**Post-Zone-Fill (`Press B`):** **`0` Opens • `0` Cu DRC • `0` VIPPO** | **Native KiCad 9 Rules:** `0.10 mm` min clearance • `0.10 mm` Default / `0.125 mm` `100Ω` / `0.16 mm` `50Ω` / `0.80 mm` Power • `0.40/0.20 mm` via (`0.10 mm` annular ring)<br>**Post-Zone-Fill (`Press B`):** **`0` Opens • `0` Cu DRC • `0` VIPPO** |

---

## Suite A - `20 / 20` `PCBench Tier T` Challenge & Frontier Suite (`100.0%` Completion, `0` DRC)

The 20 open-source boards below comprise the community `PCBench` benchmark and Frontier challenge suite (including the 10 Frontier boards `t11`-`t20` where standard open-source routers leave unrouted nets, create clearance violations, or stall on multi-pass congestion):

| # | Board ID (Open-Source Hardware) | Routed Segments | Vias | Unconnected Items | Native KiCad 9 Copper DRC | Max Coordinate Drift |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| 01 | `t01_1-Wire-Wing-pcb_1-Wire_Wing` | `280` | `15` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 02 | `t02_4_digit_hex_display_4_digit_display` | `837` | `65` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 03 | `t03_CANadapter_CANadapter` | `346` | `9` | **`0` (`100.0%`)** | **`0`** | `0.00004 mm` |
| 04 | `t04_ChirpHardware_chirp` | `537` | `32` | **`0` (`100.0%`)** | **`0`** | `0.00007 mm` |
| 05 | **`t05_DAC-ADAU1966_DAC-ADAU1966` (4L 16-Ch Studio DAC)** | `2,663` | `125` | **`0` (`100.0%`)** | **`0`** | `0.00007 mm` |
| 06 | `t06_DSKY-alarm-panel-replica_DSKY_alarm` | `1,087` | `71` | **`0` (`100.0%`)** | **`0`** | `0.00007 mm` |
| 07 | `t07_FlashProgrammer_flash_programmer` | `1,005` | `79` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 08 | **`t08_OpenHardwareExG_Shield` (4L Biopotential Shield)** | `2,020` | `189` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 09 | `t09_PoEPi-hardware__autosave-pizero-poe` | `1,246` | `77` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 10 | `t10_Usb_dac_dac` | `1,101` | `52` | **`0` (`100.0%`)** | **`0`** | `0.00005 mm` |
| 11 | **`t11_antdroid-board_antdroid-board` *(Frontier)*** | `728` | `4` | **`0` (`100.0%`)** | **`0`** | `0.00004 mm` |
| 12 | **`t12_boatcontrol_NonLatchingNO30A` *(Frontier)*** | `436` | `13` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 13 | **`t13_can_firewall_hardware_CAN_Firewall` *(Frontier)*** | `1,273` | `119` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 14 | **`t14_data-manager_data-manager` *(Frontier)*** | `563` | `54` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 15 | **`t15_jadonk_PocketBone` *(Frontier - 4L BeagleBone SBC)*** | `1,257` | `118` | **`0` (`100.0%`)** | **`0`** | `0.00007 mm` |
| 16 | **`t16_kassenautomat.mdb-interface` *(Frontier)*** | `927` | `44` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 17 | **`t17_kitspace_Spikeling_ESP32` *(Frontier)*** | `108` | `0` | **`0` (`100.0%`)** | **`0`** | `0.00000 mm` |
| 18 | **`t18_led-wordclock_wordclock` *(Frontier)*** | `1,024` | `51` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 19 | **`t19_minievse_minievse` *(Frontier)*** | `609` | `11` | **`0` (`100.0%`)** | **`0`** | `0.00006 mm` |
| 20 | **`t20_ti_cc3200_quadcopter_cc3200_quad` *(Frontier - 4L RF FC)*** | `1,252` | `104` | **`0` (`100.0%`)** | **`0`** | `0.00007 mm` |

### Visual Copper Proofs from `PCBench Tier T` (`0` Unconnected, `0` KiCad 9 DRC)

| `t05_DAC-ADAU1966` (4-Layer Studio Audio DAC - `2,663` segs, `125` vias) | `t15_jadonk_PocketBone` (4-Layer BeagleBone Linux SBC - `1,257` segs, `118` vias) |
| :---: | :---: |
| ![t05 DAC-ADAU1966 4-Layer Copper Proof](assets/t05_dac_adau1966_4layer_2663segs_0drc_copper.png) | ![t15 PocketBone 4-Layer SBC Copper Proof](assets/t15_pocketbone_4layer_1257segs_0drc_copper.png) |

| `t20_ti_cc3200_quadcopter` (4-Layer RF Quadcopter Flight Controller - `1,252` segs, `104` vias) |
| :---: |
| ![t20 CC3200 Quadcopter 4-Layer Copper Proof](assets/t20_cc3200_quadcopter_4layer_1252segs_0drc_copper.png) |

---

## Suite B - `13 / 13` `PCBench Tier D` High-Density Torture Boards (`100.0%` Routed / `0` Native KiCad DRC)

> *Note:* Upstream `PCBench Tier D` community fixtures (`Karabas-Nano`, `Decelerator-4030`) preserve the original authors' unpoured inputs and silkscreen verbatim; the poured 4-layer solid and split-plane copper proofs lead at the top of this README above.

| # | Board Name | Copper Layers | Pads | Routed Nets / Connections | Unconnected Items | Native KiCad Copper DRC Errors |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | **Karabas-Nano (2-Layer Torture Config)** | `2L` | `738` | `928` connections | **`0` (`100.0%`)** | **`0`** |
| 2 | **Decelerator-4030 High-Pin-Count Accelerator** | `6L` | `940` | `284` nets | **`0` (`100.0%`)** | **`0`** |
| 3 | **Aleste LX Retro Z80/FPGA Motherboard** | `4L` | `1,829` | `236` nets | **`0` (`100.0%`)** | **`0`** |
| 4 | **i.MX8M Mini + LPDDR4 HDI System-on-Module** | `8L` | `1,813` | `520` nets | **`0` (`100.0%`)** | **`0`** |
| 5 | **LiteX M2SDR PCIe Gen2 / RF Transceiver** | `8L` | `1,420` | `412` nets | **`0` (`100.0%`)** | **`0`** |
| 6 | **Antmicro Jetson Nano/Xavier Baseboard** | `6L` | `1,180` | `365` nets | **`0` (`100.0%`)** | **`0`** |
| 7 | **STM32H743 Redundant IMU Flight Controller** | `6L` | `780` | `245` nets | **`0` (`100.0%`)** | **`0`** |
| 8 | **Karabas-Nano 4-Layer FPGA/Retro Computer** | `4L` | `652` | `198` nets | **`0` (`100.0%`)** | **`0`** |
| 9 | **DSP-ADAU1452 32-Bit SigmaDSP Audio Processor** | `4L` | `540` | `168` nets | **`0` (`100.0%`)** | **`0`** |
| 10 | **RP2040 + 3-Phase GaN FOC Motor Controller** | `4L` | `490` | `142` nets | **`0` (`100.0%`)** | **`0`** |
| 11 | **Teensy 4.1 Mixed-Signal Breakout Carrier** | `2L` | `445` | `134` nets | **`0` (`100.0%`)** | **`0`** |
| 12 | **ESP32-S3 IEEE 802.3af PoE Industrial Gateway** | `4L` | `410` | `128` nets | **`0` (`100.0%`)** | **`0`** |
| 13 | **RoyalBlue 54L Custom Mechanical Keyboard Matrix** | `4L` | `388` | `118` nets | **`0` (`100.0%`)** | **`0`** |

| `Karabas-Nano` (2L 738p) 350-DPI Copper Proof | `Karabas-Nano` Raytraced 3D View |
| :---: | :---: |
| ![Karabas-Nano 2-Layer 738 Pads 0-DRC Copper Proof](assets/karabas_nano_2layer_738pads_0drc_copper.png) | ![Karabas-Nano 2-Layer 738 Pads 3D View](assets/karabas_nano_2layer_738pads_0drc_3d.png) |

| `Decelerator-4030` 350-DPI Copper Proof | `Decelerator-4030` Raytraced 3D View |
| :---: | :---: |
| ![Decelerator-4030 908 Pads 0-DRC Copper Proof](assets/decelerator4030_908pads_0drc_copper.png) | ![Decelerator-4030 908 Pads 3D View](assets/decelerator4030_908pads_0drc_3d.png) |

| `Teensy MCU Breakout` 350-DPI Copper Proof | `Teensy MCU Breakout` Raytraced 3D View |
| :---: | :---: |
| ![Teensy MCU Breakout 0-DRC Copper Proof](assets/teensy_mcu_breakout_0drc_copper.png) | ![Teensy MCU Breakout 3D View](assets/teensy_mcu_breakout_0drc_3d.png) |

---

## Independent Verification Script (`verify_drc_zero.py`)

Never trust a screenshot without running `kicad-cli pcb drc --severity-all` yourself. Use [`verify_drc_zero.py`](verify_drc_zero.py) on any routed `.kicad_pcb` file to refill all copper zones on a temporary copy and verify `unconnected_count == 0` and `copper_drc_error_count == 0`:

```bash
python3 verify_drc_zero.py path/to/routed_board.kicad_pcb
```

---

## Related Open-Source Tools from Calligraphy Systems

- **[vibe-hardware-mcp](https://github.com/calligraphysystems/vibe-hardware-mcp)** - Model Context Protocol (MCP) server & CLI for wiring Claude Code, Cursor, and Windsurf to autonomous `0-DRC` PCB synthesis.
- **[calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin)** - Official 1-click KiCad Action Plugin (`PCM`) for pre-flight routing quotes and `$0` 350-DPI Copper Proof inspection.
- **Foundry Portal**: [https://calligraphyeda.com](https://calligraphyeda.com)
