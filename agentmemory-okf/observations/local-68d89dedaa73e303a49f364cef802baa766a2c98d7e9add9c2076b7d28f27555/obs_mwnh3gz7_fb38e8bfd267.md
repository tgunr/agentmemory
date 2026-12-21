---
type: Observation
title: equipment-maintenance skill retrieved
description: skill_view tool returned skill definition for equipment maintenance lookup
resource: agentmemory://observation/obs_mwnh3gz7_fb38e8bfd267
tags: ["equipment maintenance", "hardware service procedure", "vendor support site lookup", "disassembly order", "observation"]
timestamp: 2026-11-19T11:34:42.352951+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 3
confidence: 1
---
# Summary

Viewed the equipment-maintenance skill definition, which documents how to service owned machines such as laser cutters, CNC routers, 3D printers, and UV printers. The skill mandates using the vendor support site as the authoritative procedure source, translating user part names to vendor terms, and answering with fastener names, counts, and reinstall tolerances in disassembly order. It warns against prying calibrated surfaces, applying force before finding shipping fasteners, and carrying procedures across machine models.

## Facts
- Skill name: equipment-maintenance
- Description: Use when opening, cleaning, or servicing an owned machine.
- Version 1.0.0, author Hermes Agent, license MIT, platforms linux macos windows
- Tags: equipment, maintenance, hardware, laser, cnc, service
- Related skills: print-cut-registration, project-cnc, product-research
- Per-machine hardware notes live in references/ (currently references/xtool-p3.md)
- Procedure: pin model and translate part name, search vendor support site FAQ, read full article, cross-check manual PDF, answer in disassembly order
- Governing rule: vendor's own support site is the procedure; forums only corroboration

## Concepts
- equipment maintenance
- hardware service procedure
- vendor support site lookup
- disassembly order

## Files
- `references/xtool-p3.md`

_Importance: 3 · Confidence: 1_
