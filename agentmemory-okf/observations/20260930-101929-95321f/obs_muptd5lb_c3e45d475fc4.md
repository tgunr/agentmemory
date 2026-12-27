---
type: file_edit
title: Updated Absolute-E re-anchor logic in G-code skill doc
description: patch to /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md
resource: agentmemory://observation/obs_muptd5lb_c3e45d475fc4
tags: ["G-code Absolute-E mode", "M82 Cura E-axis handling", "G92 re-anchoring", "E-value rebasing", "file_edit"]
timestamp: 2026-10-01T17:34:17.228235+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A documentation patch clarified how Absolute-E (M82/Cura) preserves E-axis validity when copying print moves. The old method wrapped copies in G92 E0/G92 E<restore> rebase lines; the new method re-anchors at G92 E<donor-start-E> and copies E verbatim so copy-end E matches donor-end E by construction.

## Facts
- Replaced Absolute-E (M82/Cura) wrap strategy: old used G92 E0 / G92 E<restore> rebase lines around copied moves
- New strategy inserts re-anchor with G92 E<donor-start-E> and copies E verbatim with no per-move rebasing
- Invariant: copy-end E == donor-end E by construction, keeping the surrounding absolute E stream valid
- File modified: /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md; lint skipped for .md

## Concepts
- G-code Absolute-E mode
- M82 Cura E-axis handling
- G92 re-anchoring
- E-value rebasing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 5 · Confidence: 1_
