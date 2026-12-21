---
type: discovery
title: Loaded laser-engraving skill for production art guidance
description: Skill documentation on laser marking and engraving design workflows
resource: agentmemory://observation/obs_mwninv8d_a3f15e37abb7
tags: ["laser engraving and marking", "production art SVG in millimetres", "proof measurement at 600 dpi", "material-process compatibility (IR vs CO₂ lasers)", "discovery"]
timestamp: 2026-11-19T12:18:33.561070+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

The agent loaded the laser-engraving skill to guide production art and copy for laser-marked goods. The skill stresses physical commitment, correct material/process claims (IR metal marking vs CO₂ metal limits), and proof-based measurement in millimetres before files are handed over.

## Facts
- Skill "laser-engraving" version 1.0.0 by Hermes Agent, MIT license; tags include laser, engraving, marking, anodized, svg, business-cards, plaques, signage.
- Related skills: equipment-maintenance, project-cnc, visual-design, print-cut-registration; references/xtool-p3-ir.md covers process per material.
- Governing rules: the mark is a physical commitment; never claim hardware capability it cannot deliver; machine names are shop language while buyers name objects and materials (say "carved panels," not "CNC woodworking"); measure, never estimate — verify type sizes, margins, and gaps from a rendered proof in millimetres.
- Critical material/process guardrail: the 5W IR module marks metals but cannot cut them, and CO₂ cannot process metal at all; metal never appears in a cutting-capability list, since marking aluminum is not cutting aluminum and customers read the shorter word.
- Measured type sizes on 600 dpi proofs (Arial, black anodized aluminum): category label 4.6 pt Arial Bold caps with 0.34 mm tracking (cap/x-height 1.09–1.13 mm) is the floor; detail line 6.2 pt Arial Regular (cap 1.51–1.60 mm) — observed output truncated after this.
- Workflow: pin machine/module and real envelope per module; write copy first in buckets; build art in millimetres as SVG using templates/mm_card_svg.py (emits SVG, 600 dpi proof, true-size HTML preview); run scripts/measure_proof.py on the proof PNG and include measured numbers before handover; state pre-flight checks for the laser app.

## Concepts
- laser engraving and marking
- production art SVG in millimetres
- proof measurement at 600 dpi
- material-process compatibility (IR vs CO₂ lasers)

## Files
- `references/xtool-p3-ir.md`
- `templates/mm_card_svg.py`
- `scripts/measure_proof.py`

_Importance: 5 · Confidence: 1_
