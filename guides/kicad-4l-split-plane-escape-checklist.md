# 4-Layer KiCad Split-Plane and High-Density Escape Verification Checklist (Before Ordering from JLCPCB or PCBWay)

Moving from a 2-layer board to a 4-layer stackup (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) solves routing congestion, but it also introduces subtle return-path and via-fabrication traps that basic connectivity checks miss. Use this pre-fab checklist before sending a 4-layer KiCad 8, 9, or 10 board to JLCPCB, PCBWay, or OSH Park.

## 1. Keep `In1.Cu` Ground Reference Planes Continuous

- **Avoid routing signal buses across `In1.Cu`.** Every trace cut through `In1.Cu` forces high-frequency return currents to detour around the slot, increasing loop area and EMI.
- **Watch for anti-pad trenches under dense ICs.** Rows of closely spaced through-vias can merge their plane clearance cutouts (`0.20 mm` or `0.15 mm` ring around each pad), silently slicing an inner GND or power plane into two weakly joined halves. Inspect `In1.Cu` and `In2.Cu` **after** pressing `B` to confirm solid bridges remain between pins.
- **Stitch split analog/digital grounds intentionally.** On mixed-signal boards (`GND` + `GNDA`), verify the split boundary runs cleanly under the isolation gap and connects only at your intended star/bridge point without stray signal traces crossing the gap on adjacent layers.

## 2. Match Via Geometry and Annular Rings to Your Fab Tier

Before trusting DRC, check that your `.kicad_pro` via rules match the process you plan to order:

| Fab Tier (Typical 4L) | Min Track / Space | Min Via (Pad / Drill) | Min Annular Ring | Edge Clearance |
| :--- | :---: | :---: | :---: | :---: |
| Standard 4L (`jlcpcb_4l_std`) | `0.127 mm` (`5 mil`) | `0.50 / 0.30 mm` | `0.10 mm` | `0.30 mm` |
| Fine-pitch 4L (`jlcpcb_4l_fine`) | `0.10-0.127 mm` | `0.45 / 0.20 mm` | `0.125 mm` | `0.30 mm` |

- **Avoid un-filled SMD via-in-pad.** Placing an open via inside a solder pad without paying for epoxy fill and planarization (VIPPO) causes molten solder to wick down the barrel during reflow, creating voids or tombstoned passives. Tent or plug vias only if your fab order explicitly includes it; otherwise keep fanout vias outside SMD paste pads.
- **Check hole-to-hole clearance.** Even when copper clearances pass, closely spaced vias (`< 0.25 mm` wall between drill edges) can cause drill wanders or board-house holds.

## 3. Pre-Route and Lock Sensitive Nets First

- **Crystal clocks (`XO` / `XI`):** Keep traces short, symmetric, guarded by ground copper, and free of layer-transition vias. Lock them in KiCad before running any automated router.
- **Discrete chip-down RF front-ends and matching networks:** Pre-route 50-ohm feeds and antenna keepouts with proper coplanar ground pullback, then lock the tracks so automated copper stays out of the RF corridor.
- **High-voltage creepage and high-current buck loops:** Keep switching nodes compact on outer layers and lock creepage-constrained nets according to your safety rules in `.kicad_dru`.

## 4. Verify Outer-Layer Pours and Final DRC Post-`B`

1. Keep `.kicad_pcb`, `.kicad_pro`, and `.kicad_dru` together in one directory.
2. Press **`B`** (`Edit -> Fill All Zones`).
3. Toggle visibility layer by layer (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) looking for slivered copper islands, broken return planes, or cramped pad exits.
4. Run **`kicad-cli pcb drc --severity-all`** and confirm `0` unconnected items and `0` error-severity violations.

## 5. Study Real Verified 4-Layer KiCad Boards

Four of the 12 downloadable boards on our public Proof Wall are real 4-layer open-hardware designs verified to `0` opens and `0` copper DRC errors post-`B` (clean `45-degree` octilinear copper with companion `.kicad_pro` rules):

- **`pocketbone_4l_sbc`** (`4L`, `611` pads, BGA escape routing): [Download `.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/pocketbone_4l_sbc.zip)
- **`4l_split_plane_471pad`** (`4L`, `471` pads, `5` split power/ground zones): [Download `.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/4l_split_plane_471pad.zip)
- **`marine_relay_4l_inner_gnd`** (`4L`, `200` pads, `2` zones, solid inner GND plane): [Download `.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/marine_relay_4l_inner_gnd.zip)
- **`easyduino_atmega_4l`** (`4L`, `186` pads, `9` copper zones): [Download `.zip`](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark/raw/main/verified_proofs/easyduino_atmega_4l.zip)

Browse all 12 boards with Copper / 3D toggles at **[https://calligraphyeda.com/benchmarks](https://calligraphyeda.com/benchmarks)**.

## Honest 4-Layer Scope & How to Test Your Own Board

- **Plugin (KiCad 8/9/10/11, MIT, `File -> Revert` backup):** [https://github.com/calligraphysystems/calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin)
- **MCP Server (`Claude Code`, `Cursor`, `Codex`, `Antigravity`):** [https://github.com/calligraphysystems-admin/vibe-hardware-mcp](https://github.com/calligraphysystems-admin/vibe-hardware-mcp)
- **Verified scope today:** 2L and 4L through-via boards up to `600` pads (`5/6` on real-world 4L `Easyduino`, `19/20` baseline `PCBench Tier T`, `3/15` extreme `Tier D` torture fixtures). Try open-source `2L <= 250` pads free with code **`OPENHW`**, and pay `$0` on any board that fails to reach `0/0` DRC after pressing `B`.
