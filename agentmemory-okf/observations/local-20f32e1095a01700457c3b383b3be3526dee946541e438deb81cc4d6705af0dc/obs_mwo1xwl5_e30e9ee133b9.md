---
type: discovery
title: Skill Discovery: laser-engraving
description: Detailed documentation for laser engraving and marking workflows
resource: agentmemory://observation/obs_mwo1xwl5_e30e9ee133b9
tags: ["laser engraving", "SVG production art", "physical dimension verification", "material processing limits", "ablation typography", "discovery"]
timestamp: 2026-11-19T21:18:14.570666+00:00
source: agentmemory
session_id: local-20f32e1095a01700457c3b383b3be3526dee946541e438deb81cc4d6705af0dc
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition and operational procedure for the 'laser-engraving' skill. This provides specific technical constraints for designing laser-ready files, including material-specific limitations and mandatory verification steps via measurement scripts.

## Facts
- Skill focuses on production art and content layout for engraved goods (cards, plaques, signage, etc.).
- Strict requirement to use SVG in millimetres for physical accuracy.
- Core distinction: IR module can mark metals but not cut them; CO2 cannot process metal.
- Standard workflow requires using `templates/mm_card_svg.py` for art and `scripts/measure_proof.py` for verification.
- Minimum readable size for category labels is 4.6 pt Arial Bold (approx 1.1mm x-height).

## Concepts
- laser engraving
- SVG production art
- physical dimension verification
- material processing limits
- ablation typography

## Files
- `templates/mm_card_svg.py`
- `scripts/measure_proof.py`
- `references/xtool-p3-ir.md`

_Importance: 5 · Confidence: 1_
