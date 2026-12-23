# Preventing KiCad `.kicad_pro` and `.kicad_dru` Rule Drift (Specctra `.ses` Round-Trips vs. Verbatim Project Rules)

One of the most frustrating surprises in KiCad automation happens when a board routed cleanly outside KiCad comes back with 10 to 20 sudden clearance violations, undersized power traces, or wrong via drills. In most cases, the router did not ignore your rules randomly: the design rules simply never survived the file handoff.

This teardown explains where KiCad stores its real rules, why bare `.kicad_pcb` uploads and Specctra `.dsn`/`.ses` round-trips silently lose them, and how to lock exact rule parity end-to-end.

## Where KiCad Actually Stores Your Design Rules

Many engineers assume everything needed for routing lives inside `.kicad_pcb`. It does not:

| File | What Lives Inside | What Breaks If Missing |
| :--- | :--- | :--- |
| `.kicad_pcb` | Footprints, pads, nets, tracks, vias, zones, board outline | Copper geometry only; no custom netclass table |
| `.kicad_pro` | Netclass definitions (clearance, track width, via size/drill, diff pair width/gap), net-to-class assignments, board setup constraints | KiCad silently falls back to default `0.20 mm` clearance and `0.25 mm` trace width |
| `.kicad_dru` | Custom DRC rule expressions (high-voltage creepage, courtyard/keepout overrides, fine-pitch pad necks, zone clearance exceptions) | Custom exceptions vanish, creating false DRC errors or unsafe spacing |

## Real-World Example: False Clearance Failures From a Bare `.kicad_pcb`

On a real 4-layer ATmega board (`Easyduino_Atmega`), the project's `.kicad_pro` defined a `0.15 mm` netclass clearance. When we ran `kicad-cli pcb drc --severity-all` on a **bare** `.kicad_pcb` copy without its companion `.kicad_pro`, KiCad fell back to default `0.20 mm` clearance and reported **10 to 19 false clearance errors**. Running the exact same routed copper with its companion `.kicad_pro` beside it immediately scored **`0` opens and `0` copper DRC errors** after pressing `B`.

## Three Ways Specctra `.dsn` / `.ses` Workflows Cause Drift

Traditional external autorouters (including Freerouting workflows) rely on exporting a Specctra `.dsn` file, routing externally, and re-importing a `.ses` session file:

1. **Custom `.kicad_dru` rules do not map cleanly to `.dsn`.** Conditional rules (for example, net-pair creepage, region-scoped clearance necks near a 0.40 mm QFN, or layer-specific via limits) are often flattened or dropped during export.
2. **Power rails revert to Default width.** If netclass assignments are incomplete or flattened inside the `.dsn`, high-current supply nets come back routed at signal width (`0.15 mm` or `0.20 mm`) instead of power width.
3. **Coordinate quantization and pad drift.** Unit conversions between nanometers, micrometers, and mils during `.dsn`/`.ses` round-trips can nudge tracks slightly off pad centers or clip tight clearance corridors by a few micrometers, causing edge-case DRC errors once zones refill.

## How to Guarantee Verbatim Rule Parity Before Routing

Follow this 4-step checklist whether you route manually, run a script, or submit a job to an external tool:

1. **Always package the project triad together:** Include `.kicad_pcb`, `.kicad_pro`, and `.kicad_dru` (if present) in the same folder or `.zip` archive before routing or running DRC.
2. **Audit your Default netclass before routing:** Check that power rails, differential pairs, and RF nets are assigned to explicit netclasses rather than sitting in `Default`.
3. **Pick an explicit fab profile if you have no `.kicad_pro`:** On bare `.kicad_pcb` tests, explicitly bind a real fab rule set (for example JLCPCB 4-layer `0.127 mm / 0.15 mm` clearance and `0.45/0.20 mm` vias, or JLCPCB 2-layer standard `0.20 mm`) rather than trusting KiCad defaults.
4. **Verify the delivered file against your original rules:** Copy your original `.kicad_pro` and `.kicad_dru` next to the returned `.kicad_pcb`, press `B` to refill zones, and confirm `0` opens, `0` copper DRC errors, and `0.00000 mm` footprint drift.

## Pre-Flight Rule Checks and Verifiable `.zip` Proofs

Every bundle on our Proof Wall ships as a `.zip` containing **both** `*_routed.kicad_pcb` and its exact companion `*_routed.kicad_pro`, so KiCad loads the true design rules automatically when you unzip and press `B`:

- **12-Board Interactive Proof Wall (Copper / 3D + `.zip` downloads):** [https://calligraphyeda.com/benchmarks](https://calligraphyeda.com/benchmarks)
- **Batch CLI DRC Audit (`verify_drc_zero.py --all`):** [https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark)

## Route With Verbatim `.kicad_pro` / `.kicad_dru` Binding (`$0 OPENHW`)

Calligraphy EDA accepts a project `.zip` (preserving your `.kicad_pro` and `.kicad_dru` verbatim and returning `routed.kicad_pro` beside `routed.kicad_pcb`) or lets you bind explicit `jlcpcb_4l_fine`, `jlcpcb_2l_std`, or `kicad_default` profiles on bare `.kicad_pcb` uploads.

- **KiCad 8/9/10/11 Plugin (MIT, `File -> Revert` backup):** [https://github.com/calligraphysystems/calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin)
- **MCP Server (`Claude Code`, `Cursor`, `Codex`, `Antigravity`):** [https://github.com/calligraphysystems-admin/vibe-hardware-mcp](https://github.com/calligraphysystems-admin/vibe-hardware-mcp)
- **Current honest scope:** KiCad 8/9/10, 2L and 4L through-via boards up to `600` pads (`5/6` on real-world 4L `Easyduino` boards, `19/20` baseline `PCBench Tier T`, `3/15` extreme `Tier D` torture fixtures). Free on open-source `2L <= 250` pads with code **`OPENHW`**, and `$0` charged on paid tiers if a board does not close to `0/0` post-`B`.
