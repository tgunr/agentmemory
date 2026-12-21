---
type: Fact
title: # Set kerf compensation for XTool P3

source: hermes
session_id: local-c977ea353
description: # Set kerf compensation for XTool P3

source: hermes
session_id: local-c977ea353b8cce3758bc5a1540ce5e26820ec6c29e62d0c35905daf64283ea95
resource: hermes://session/local-c977ea353b8cce3758bc5a1540ce5e2
resource: agentmemory://memory/mem_mxubkuo3_d15e33674fa7
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-19T11:14:19.647Z
source: agentmemory
strength: 7
---
# Content

# Set kerf compensation for XTool P3

source: hermes
session_id: local-c977ea353b8cce3758bc5a1540ce5e26820ec6c29e62d0c35905daf64283ea95
resource: hermes://session/local-c977ea353b8cce3758bc5a1540ce5e26820ec6c29e62d0c35905daf64283ea95

# Conversation

- **Session ID:** `local-c977ea353b8cce3758bc5a1540ce5e26820ec6c29e62d0c35905daf64283ea95`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T22:26:04Z
- **Ended:** 2026-12-16T11:54:33Z
- **Messages:** 2
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 26662 in / 3691 out

---

### 👤 User — 2026-12-15T22:26:07Z

on xtool P3 80w CO2 laser when cutting parts that need to fit together, how do I set the kerf for the pocket side and the kerf for the inlay? In other words if part A fits inside of part B, what are the curve settings for A and B?

### 🤖 Assistant — 2026-12-15T22:27:12Z

## The core geometry

Kerf `k` is the width of material the beam removes, centered on the vector path. That means:

- An **inner contour** (pocket/hole) comes out **bigger** than drawn by `k`
- An **outer contour** (the inlay part) comes out **smaller** than drawn by `k`

So if you draw both at the same nominal size, the fit is loose by roughly `2k` (0.3 mm at k = 0.15). That's why parts rattle instead of pressing.

## The offsets

Work per side (radial), not per diameter:

| Part | Offset | Direction |
|---|---|---|
| A — inlay (male, outer contour) | `+k/2` | outward |
| B — pocket (female, inner contour) | `−k/2` | inward |

That pair gives a **zero-clearance nominal fit**. Then add your fit allowance `g` (radial):

- **Slip fit:** A gets `+k/2 − g`, B gets `−k/2 − g` (g ≈ 0.05–0.1 mm)
- **Press fit (wood):** A gets `+k/2 + g`, B gets `−k/2 + g` (g ≈ 0.02–0.05 mm interference)
- **Snap/glue fit (acrylic):** g ≈ 0.02 mm

If you want symmetric numbers instead: offset both by `±(k/2 − g/2)`, A positive, B negative.

## Measure your actual kerf

Don't trust a spec sheet — kerf moves with material, thickness, focus, power, air assist, and lens condition.

1. Cut a 20 mm square hole and a 20 mm square part in the same material and thickness.
2. Calipers: `k ≈ (hole − 20)` and also `k ≈ (20 − part)`. Average the two.
3. Typical P3 CO2 values: acrylic 3 mm ≈ 0.10–0.15 mm, ply 3 mm ≈ 0.15–0.20, MDF ≈ 0.18–0.25, 6 mm ply ≈ 0.25–0.30.

## Where to put it in software

- **xTool XCS:** no per-layer kerf field. Use the **Offset** tool on each vector (the value is per side, in mm) with the numbers above, and keep the originals as construction geometry.
- **LightBurn:** `Kerf offset` in the layer's cut settings is applied per side and is *positive outward* for closed shapes — so set `+k/2` on the inlay layer and `−k/2` on the pocket layer. Because it's per layer, put A and B on separate layers.
- **Vectric / Aspire inlay toolpath:** there's an explicit "glue gap / allowance" field on top of the male/female split — set the gap to `2g` and it handles the direction for you.

## Two gotchas that bite people

**Taper.** CO2 cuts are wider at the top than the bottom, so a pocket cut at partial depth (a shallow engraved inlay) has a smaller footprint on the floor than the wall. If the inlay seat is at depth, measure kerf at that depth, not from a through cut. Simplest fix: cut the pocket through, or run a test coupon at the real depth.

**Order and material.** Cut inner contours first, then outer, and cut the inlay piece and the pocket from the same sheet and same run. A 0.1 mm offset is meaningless if the plywood is 0.15 mm thicker in one corner.

## Fastest practical route

Cut one test grid: a 10 mm square pocket and a 10 mm square plug, repeated with offsets 0, 0.05, 0.10, 0.15, 0.20 mm (labeled by engraving). Ten minutes of cutting gives you the exact pair for your material instead of arithmetic that assumes kerf is constant.
