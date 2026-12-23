# Why KiCad Boards Pass DRC Until You Press B (And How to Verify Copper After Fresh Zone Refill)

If you have ever finished routing a KiCad board, seen zero DRC errors, sent Gerbers to fab, or opened an autorouted file only to hit `B` (Fill All Zones) and watch 20 clearance errors appear, you have met stale zone-fill polygons.

This guide explains why stale fills hide real shorts and opens in KiCad 8, 9, and 10, what to check after refilling zones, and the exact command-line gate to run before ordering boards.

## Why Pre-Refill DRC Numbers Cannot Be Trusted

KiCad stores both a zone's outline (`polygon`) and its last computed copper pour (`filled_polygon`) inside the `.kicad_pcb` file. When a script, autorouter, or manual edit moves tracks or vias without regenerating every zone pour:

1. **Clearance violations vanish temporarily.** A new signal track can pass right through an old `filled_polygon` without updating the copper cutout, or an old pour can bridge right up against a shifted pad.
2. **Hidden ground islands appear after `B`.** A zone that looked connected before refilling can split into isolated copper islands once real clearances carve around newly added traces and vias. The ratsnest suddenly lights up with unconnected GND pads.
3. **Thermal-relief spokes disappear silently.** A through-hole or SMD pad sitting inside a dense area may lose its thermal spokes after `B` recalculates clearances against neighboring nets, leaving a floating pad or a cold-solder thermal choke.
4. **Outer-layer pours collide with fine-pitch fanouts.** On 2-layer and 4-layer boards with poured `F.Cu` and `B.Cu` ground planes, narrow channels between 0.50 mm QFN or TQFP pads often shrink below minimum copper sliver width, triggering unexpected DRC clearances or starving return paths.

## Exact Verification Workflow (KiCad GUI and Headless CLI)

### Option 1: KiCad PCB Editor GUI
1. Open the routed `.kicad_pcb` file with its exact companion `.kicad_pro` (and `.kicad_dru` if used) in the same folder.
2. Press **`B`** (`Edit -> Fill All Zones`).
3. Open **`Inspect -> Design Rules Checker`** and click **`Run DRC`**.
4. Confirm **both** tabs show zero errors:
   - **`Violations`**: `0` copper/clearance/width/via/annular-ring/edge-clearance errors.
   - **`Unconnected Items`**: `0` airwires (including every GND pad inside copper pours).

### Option 2: Headless Command-Line Gate (`kicad-cli` + `pcbnew`)
For repeatable CI checks or auditing boards before fab, refill zones on a disposable copy first so you never overwrite your working file:

```python
import shutil
import subprocess
from pathlib import Path
import pcbnew

src = Path("board_routed.kicad_pcb")
tmp = Path("/tmp/board_verify.kicad_pcb")
shutil.copy2(src, tmp)

# Keep companion design rules beside the temp PCB!
for ext in (".kicad_pro", ".kicad_dru"):
    comp = src.with_suffix(ext)
    if comp.is_file():
        shutil.copy2(comp, tmp.with_suffix(ext))

board = pcbnew.LoadBoard(str(tmp))
if len(list(board.Zones())) > 0:
    pcbnew.ZONE_FILLER(board).Fill(board.Zones())
    pcbnew.SaveBoard(str(tmp), board)

subprocess.run(
    [
        "kicad-cli", "pcb", "drc",
        "--severity-all",
        "--format", "json",
        "--output", "/tmp/drc_report.json",
        str(tmp),
    ],
    check=False,
)
```

Read `/tmp/drc_report.json` and check that `len(report["unconnected_items"]) == 0` and zero entries in `report["violations"]` have `severity == "error"`.

## Three Subtle Post-`B` Traps to Watch For

- **Missing `.kicad_pro` beside the board:** Running `kicad-cli` on a lone `.kicad_pcb` forces KiCad back to default `0.20 mm` clearances instead of your project's netclass rules (for example `0.15 mm` or `0.127 mm`). Always copy `.kicad_pro` and `.kicad_dru` alongside the PCB.
- **Unconnected inner planes:** Check that `In1.Cu` GND or `In2.Cu` power pours do not get cut completely by dense clusters of vias creating an "anti-pad trench" that severs a corner of the board.
- **Solder-mask slivers and silkscreen on pads:** Warnings do not block electrical continuity, but copper-to-edge clearances (`0.30 mm` typical at JLCPCB) and drill-to-drill spacing can reject an order even when net connectivity is complete.

## Inspect 12 Verified Post-`B` KiCad Boards Yourself

Do not trust screenshots that hide the DRC dialog. Every board on our public Proof Wall is a clean `45-degree` octilinear `.kicad_pcb` bundled with its exact `.kicad_pro` rules and verified to `0` opens and `0` copper DRC errors after a fresh zone refill:

- **Interactive Proof Wall (Copper / 3D toggles + `.zip` downloads):** [https://calligraphyeda.com/benchmarks](https://calligraphyeda.com/benchmarks)
- **Batch CLI Verification (`verify_drc_zero.py --all`):** [https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark](https://github.com/calligraphysystems-admin/open-pcb-routing-benchmark)
- **Good poured boards to test right now:** `easyduino_atmega_4l` (4L, 9 zones), `4l_split_plane_471pad` (4L, 5 zones), `marine_relay_4l_inner_gnd` (4L, 2 zones), and `trouting_2l_poured` (2L, 1 zone).

## Try It on Your Placed KiCad Board (`$0 OPENHW`)

- **KiCad 8/9/10/11 Action Plugin (MIT, `File -> Revert` backup):** [https://github.com/calligraphysystems/calligraphy-kicad-plugin](https://github.com/calligraphysystems/calligraphy-kicad-plugin)
- **Remote MCP Server (`Claude Code`, `Cursor`, `Codex`, `Antigravity`):** [https://github.com/calligraphysystems-admin/vibe-hardware-mcp](https://github.com/calligraphysystems-admin/vibe-hardware-mcp)
- **Free Open-Hardware Grant (`OPENHW`):** Open-source 2-layer boards up to `250` pads route for `$0.00` (no card or wallet needed). Paid `2L`/`4L` tiers (`<= 600` pads) charge `$0` unless verified to `0` opens and `0` copper DRC errors after pressing `B`.
