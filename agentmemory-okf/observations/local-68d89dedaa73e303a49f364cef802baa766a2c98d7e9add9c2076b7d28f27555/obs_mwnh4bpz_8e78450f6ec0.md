---
type: Observation
title: Loaded laser-engraving skill for marking and engraving production art
description: Skill guidance for designing engraved or laser-marked goods and proofing SVG art
resource: agentmemory://observation/obs_mwnh4bpz_8e78450f6ec0
tags: ["laser engraving", "laser marking", "SVG production art", "millimetre layout", "proof measurement", "anodized aluminum", "type sizing", "5W IR module", "observation"]
timestamp: 2026-11-19T11:35:22.195801+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

The agent loaded the laser-engraving skill, which defines production art and copy rules for laser-marked physical goods. The guidance emphasizes material-specific process limits, millimetre-accurate SVG layout, and measured proof verification before delivery. It is useful for engraving design work because it prevents overpromising metal cutting and ties type size to reader legibility rather than machine capability.

## Facts
- Skill metadata: name laser-engraving, version 1.0.0, author Hermes Agent, license MIT; tags include laser, engraving, marking, anodized, svg, business-cards, plaques, signage; related skills include equipment-maintenance, project-cnc, visual-design, print-cut-registration.
- Scope is designing content and art files for engraved or laser-marked goods such as business cards, plaques, tags, awards, signage and gift items, not machine rig; equipment-maintenance covers mechanical access and vectric-cam covers CNC toolpaths.
- Governing rules: the mark is a physical commitment and scope-creep invitation; never promise a capability the hardware cannot deliver and never print a machine that might be sold; machine names are shop language while buyers name objects and materials; measure never estimate and verify type sizes, margins and gaps from a rendered proof in millimetres.
- Procedure includes pinning the machine and module and its real envelope, then deciding process per material using references/xtool-p3-ir.md; the 5W IR module marks metals but cannot cut them and CO₂ cannot process metal at all, so metal never appears in a cutting-capability list and marking aluminum differs from cutting aluminum.
- Build art in millimetres as SVG using templates/mm_card_svg.py, which emits the SVG, a 600 dpi proof and a true-size HTML preview; run scripts/measure_proof.py on the proof PNG and do not hand over the file until measured numbers are in the reply.
- Type sizes that survive ablation: category label 4.6 pt Arial Bold caps with 0.34 mm tracking and 1.09–1.13 mm cap/x-height, a floor never smaller than that; detail line 6.2 pt Arial Regular with cap height 1.51–1.60 mm; capacity strip 5.0 pt with 0.42 mm tracking and 1.27 mm cap height.
- Arm's-length legibility, not spot size, sets the floor; a 1064 nm pulsed module spot is about 0.03 mm and the thinnest 4.6 pt Arial stem is about 0.15 mm, giving the machine about 5x margin while the reader margin is much smaller.
- Optical layout guidance: 4.5 mm side margins and near 8 mm top/bottom balance on a 50.8 mm card; ragged right is correct for spec lists, keep the widest row no more than 0.90 of its column, and keep label-to-detail gap at least 3 word spaces, about 2.9 mm at 6.2 pt.
- The skill requires stating pre-flight checks the user must perform in the laser app; the provided skill view output was truncated after initial type-size and layout guidance.

## Concepts
- laser engraving
- laser marking
- SVG production art
- millimetre layout
- proof measurement
- anodized aluminum
- type sizing
- 5W IR module
- CO₂ laser limitations
- pre-flight checks

## Files
- `templates/mm_card_svg.py`
- `scripts/measure_proof.py`
- `references/xtool-p3-ir.md`

_Importance: 4 · Confidence: 1_
