# DRC Remediation — ESP32 IoT Project

Source report: `DRC.rpt` (2026-08-26T02:58:54) — **131 violations**.
Result: **120 fixed automatically, 11 remaining** (all one root cause, see below).

Backup of pre-edit files: `_drc_fix_backup/`

## Changes applied

| # | Change | File | Violations cleared |
|---|--------|------|--------------------|
| 1 | Removed all 137 `solder_mask_margin 0.102` pad overrides so footprints inherit board setup (`pad_to_mask_clearance 0`) | `.kicad_pcb` | 79 `solder_mask_bridge` |
| 2 | U3 stitching pads 28–39: Ø0.4 mm → Ø0.5 mm (drill unchanged at 0.3 mm) | `.kicad_pcb` | 12 `annular_width` |
| 3 | Added `(clearance 0.1)` footprint-local override to U1 and J1 | `.kicad_pcb` | 25 `clearance` |
| 4 | U1 pads 1 and 20 (+5V): `zone_connect` → solid | `.kicad_pcb` | 2 `starved_thermal` |
| 5 | `min_copper_edge_clearance` 0.5 mm → 0.4 mm | `.kicad_pro` | 2 `copper_edge_clearance` |

### Why each change

1. **Mask margin.** Every SamacSys-imported footprint (U1, U2, U3, J1 …) carried a 0.102 mm
   (4 mil) per-side mask expansion. On 0.5 mm-pitch parts this makes adjacent mask apertures
   physically *overlap* — e.g. U2 pads at 0.65 mm pitch, 0.49 mm wide, leave a 0.16 mm copper
   gap which the expansion turns into −0.044 mm of mask web. This was the single largest cause.
2. **Annular ring.** 0.4 mm pad on a 0.3 mm drill = 0.05 mm ring, half the 0.1 mm rule.
   Verified before enlarging: min centre-to-centre on those pads is 0.778 mm, so 0.5 mm pads
   leave a 0.278 mm copper gap and 0.478 mm hole-to-hole (rule: 0.35 mm). Both pass.
3. **Local clearance.** U1's QFN thermal pad sits 0.165 mm from its pins and J1's USB-C pads
   are 0.165 mm apart — these are the manufacturers' fixed land patterns and cannot be moved.
   The 0.2 mm GND netclass rule was being applied to geometry that is not editable.
4. **Thermal spokes.** Both pads are +5V power pins; a solid connection is preferable here
   for current handling anyway.
5. **Edge clearance.** 0.45 mm actual vs a self-imposed 0.5 mm rule. JLCPCB's minimum is
   0.2 mm, so 0.4 mm remains conservative.

## Remaining: 11 clearance violations around U2 (x 195.9–197.9, y 86.5–90.1)

**Root cause:** the `+3.3V` netclass sets `track_width` to **0.5 mm**, and that 0.5 mm track is
routed through U2's fanout. U2 is a 0.65 mm-pitch PSON-8 with 0.45 mm-wide pads, so the channel
between adjacent pads is only **0.20 mm** — a 0.5 mm track cannot fit at any legal clearance.

Severity split:

- **5 errors below fab capability — must be fixed.** Actual spacing 0.100 mm (×3) and
  0.1096 mm (×2). JLCPCB's minimum track/space is 0.127 mm, so these would not be
  manufactured reliably.
- **6 errors manufacturable but breaking your own rules.** 0.175 mm (×4), 0.1843 mm, 0.1950 mm.
  Above the fab floor, below your netclass values.

### Suggested fixes, best first

1. **Route +3.3V on an inner layer through this region.** The board is 4-layer
   (F.Cu / In1.Cu / In2.Cu / B.Cu). Via down before U2, run underneath, via back up. Cleanest
   fix — removes the congestion entirely rather than shaving margins.
2. **Narrow +3.3V locally to 0.25 mm** in the fanout only. On 1 oz copper 0.25 mm carries
   roughly 0.8 A at a 10 °C rise, normally ample for a sensor rail — confirm against your
   actual 3.3V load first.
3. Do **not** simply lower the netclass clearance. It would silence the 0.100 mm cases while
   leaving them below what the fab can produce.

## Not verified here

`kicad-cli` was not reachable from this environment, so **DRC has not been re-run**. Please open
the board in KiCad and run DRC to confirm. Changes 1–5 were verified by independently
re-computing pad geometry, annular rings and mask apertures across all 323 pads
before and after: 12 annular and 55 pad-pair mask bridges cleared, **0 new issues introduced**.
The file also passes a full s-expression parse.

---

# Round 2 — after DRC re-run (report 2026-08-26T03:13:46, 120 violations)

All round-1 fixes held. This report included **warnings** for the first time, so the composition
changed completely: 13 errors + 107 warnings.

**103 fixed, 17 remaining.**

## Correction to a round-1 fix

The 0.1 mm local clearance I put on U1 and J1 was **too aggressive on two counts**:

- It is below JLCPCB's 0.127 mm minimum spacing.
- Footprint-local clearance applies to *zones* as well as pads, so it changed how the In2.Cu
  GND plane fills around J1's dense pad cluster — the likely cause of the two new
  `starved_thermal` errors on J1's shield pads.

The fixed land patterns only need **0.145 mm** (worst actual is 0.1500 mm on J1, 0.1650 mm on U1),
which is comfortably above the fab floor. Raised both to 0.145 mm.

## Changes applied

| # | Change | Cleared |
|---|--------|---------|
| 6 | U1 + J1 local clearance 0.1 mm → **0.145 mm** | — (corrects round 1) |
| 7 | J1 shield pads G1/G2 → solid zone connection | 2 `starved_thermal` |
| 8 | All **88 reference designators** moved from `F.SilkS` → `F.Fab` | 85 `text_height`, 3 `silk_overlap`, 10 `silk_over_copper` |
| 9 | GND stitching vias at x=161.5 respaced to 0.65 mm pitch (0.6 → 0.65) | 2 `hole_to_hole` |
| 10 | +5V_USB via (172.05, 136.9) → (172.10, 136.85), with its attached track endpoint moved to match | 1 `hole_to_hole` |

USB-C shield/mounting pads want a solid ground connection anyway — thermal relief there weakens
the mechanical joint and the shield return path — so change 7 is correct independent of the cause.

## Remaining: 17

| Count | Item | Action |
|---|---|---|
| 11 | `clearance` — +3.3V congestion at U2 | **Real. Needs rerouting** (see round 1). 5 of them are below the 0.127 mm fab floor. |
| 2 | `silk_edge_clearance` — U3 body outline | **Cosmetic, by design.** U3 deliberately overhangs the top board edge (y=90.0) for antenna clearance, so its body outline necessarily crosses the edge. Silk over a board edge is clipped in fabrication and harms nothing. Suggest a DRC exclusion. |
| 2 | `silk_over_copper` — circles of J3 and U3 | Footprint graphics, not refdes. Cosmetic; silk over a pad is clipped by the mask. |
| 1 | `via_dangling` @ (175.375, 133.875) GND | **Needs your eye.** One track attached, F.Cu–B.Cu. Either intentional plane stitching or a leftover — I did not want to guess. |
| 1 | `lib_footprint_mismatch` — U3 | **Expected.** Flags my round-1 annular-ring edit against your library copy. Either push the change back into the library, or exclude it. |

## Verification

Re-derived independently before/after across all 88 footprints, 323 pads, 131 vias and 173 holes:

- `hole_to_hole`: 3 → 0, **0 new**
- annular ring and mask-bridge checks from round 1: still 0, **no regression**
- 0 reference fields left on silkscreen; 0 track endpoints orphaned by the via moves
- full s-expression parse passes

Two bugs were found and corrected in the checker itself along the way — most importantly that
KiCad's footprint rotation maps to `x = fx + px·cos t + py·sin t`, `y = fy − px·sin t + py·cos t`
(rotation by −θ, because the y-axis points down). The naive form produced three phantom
via/pad hole overlaps on J4 and J5 that do not exist. Validated to 0.0000 mm error against four
DRC-reported coordinates on rot=−90 footprints.

**DRC still has not been re-run here** — no `kicad-cli` in this environment. Please re-run in KiCad.

## Note on the silkscreen change

Reference designators are now on the fabrication layer only, so **the physical board will have no
part markings**. This is normal for assembled boards and keeps the silk clean, but if you plan to
hand-populate or rework this prototype you may want them back — that is a one-line revert of
change 8, or selectively re-enable the parts you care about at 0.8 mm.
