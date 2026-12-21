---
type: Observation
title: Created laser-engraving skill for production art and marking
description: Skill creation in cnc-cam category covering laser engraving and marking workflows
resource: agentmemory://observation/obs_mwnh46bv_ec4e9aeed6c2
tags: ["laser engraving", "laser marking", "SVG production art", "proof measurement", "type sizing", "metal marking versus cutting", "CNC CAM", "observation"]
timestamp: 2026-11-19T11:35:15.198640+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 6
confidence: 1
---
# Summary

A new laser-engraving skill was created to standardize production artwork and marking copy for physical goods. It encodes safety and capability constraints, measured type sizes, and a proof-based layout workflow intended to prevent files from being sent to a laser before measured verification.

## Facts
- Created skill "laser-engraving" version 1.0.0, author Hermes Agent, license MIT, category cnc-cam; tags include laser, engraving, marking, anodized, svg, business-cards, plaques, signage.
- Skill covers content and art files for marked physical goods such as business cards, plaques, tags, awards, signage, and gift items; it defers machine service to equipment-maintenance and CNC toolpaths to vectric-cam.
- Governing rules: the mark is a physical commitment, machine names are shop language while buyers name objects and materials, and measurements must come from a rendered proof in millimetres rather than font-metric arithmetic.
- Critical process guardrail: the 5W IR module marks metals but cannot cut them, and CO₂ cannot process metal at all, so metal must never appear in a cutting-capability list.
- Measured 600 dpi type sizes on black anodized aluminum: category label 4.6 pt Arial Bold caps with 0.34 mm tracking (cap/x-height 1.09–1.13 mm, never smaller floor); detail line 6.2 pt Arial Regular (cap 1.51–1.60 mm); capacity strip 5.0 pt with 0.42 mm tracking (1.27 mm).
- Layout guidance: 4.5 mm side optical margins and top/bottom near 8 mm on a 50.8 mm card; ragged right is correct for spec lists, widest row at most 0.90 of its column, and label-to-detail gap at least 3 word spaces (about 2.9 mm at 6.2 pt).
- Workflow: pin machine and module envelope from its reference file, decide process per material using references/xtool-p3-ir.md, write copy in 3–4 buckets ordered by margin, build mm-scale SVG with templates/mm_card_svg.py, run scripts/measure_proof.py on the 600 dpi proof, and state pre-flight checks for the laser app.

## Concepts
- laser engraving
- laser marking
- SVG production art
- proof measurement
- type sizing
- metal marking versus cutting
- CNC CAM

## Files
- `references/xtool-p3-ir.md`
- `templates/mm_card_svg.py`
- `scripts/measure_proof.py`

_Importance: 6 · Confidence: 1_
