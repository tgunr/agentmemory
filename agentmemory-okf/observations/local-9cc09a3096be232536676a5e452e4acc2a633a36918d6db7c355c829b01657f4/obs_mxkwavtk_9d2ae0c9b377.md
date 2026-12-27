---
type: file_edit
title: Patched SKILL.md in product-research skill with AtomM catalog demand proxy guidance
description: skill_manage patch operation added guidance on using AtomM project catalogs as a demand proxy for maker/CNC category sizing
resource: agentmemory://observation/obs_mxkwavtk_9d2ae0c9b377
tags: ["skill management", "SKILL.md patching", "product research", "demand estimation", "AtomM catalog", "maker/CNC category sizing", "web scraping", "cross-skill reference", "file_edit"]
timestamp: 2026-12-12T20:56:46.232708+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A skill maintenance operation patched the product-research SKILL.md to add a note directing users to AtomM project catalogs as a demand proxy for maker/CNC category sizing, with the extraction recipe living in the web-scraping skill. This improves cross-skill discoverability and standardizes how demand estimates are sourced.

## Facts
- skill_manage patch operation succeeded on SKILL.md for the product-research skill (operations_applied: 1, success: true)
- Added bullet: for maker/CNC category sizing ("how much demand is there for X?"), AtomM's project catalogs are a usable demand proxy via per-category project counts with a machine filter (e.g. P3 laser, UV printer)
- Patch notes that extraction recipe and machine codes are documented in the web-scraping skill at references/atomm-catalog.md
- Existing retained text: for most small-batch physical goods labour and packaging dominate consumables, so charge is minutes per unit; piece count and cut complexity are then a style choice, and the customer is billed by size

## Concepts
- skill management
- SKILL.md patching
- product research
- demand estimation
- AtomM catalog
- maker/CNC category sizing
- web scraping
- cross-skill reference

## Files
- `SKILL.md`
- `references/atomm-catalog.md`

_Importance: 5 · Confidence: 1_
