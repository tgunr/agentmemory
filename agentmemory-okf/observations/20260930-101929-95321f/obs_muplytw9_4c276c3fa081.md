---
type: Error
title: Skill patch refused: gcode-stacked-prints not curator-managed
description: Background curator attempted 7 documentation patches to a user-owned skill; all were blocked.
resource: agentmemory://observation/obs_muplytw9_4c276c3fa081
tags: ["skill curation", "skill patch", "G-code stacked prints", "absolute E M82", "relative E M83", "gap filling", "autonomous curation policy", "hermes curator adopt", "error"]
timestamp: 2026-10-01T14:07:11.574837+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The background curator tried to update the gcode-stacked-prints skill documentation but was blocked by a policy check because the skill has no curator owner (created_by=None). As a result none of the seven planned edits landed, and the user must explicitly adopt the skill before autonomous curation can proceed.

## Facts
- The skill_manage patch batch targeted skill 'gcode-stacked-prints' with seven patch operations covering absolute-E M82 re-anchoring, idempotent re-run detection, embedded-engine wrapper maintenance, per-line keying, --z-gap 6.6 placement, relative-E versus absolute-E script coverage, and at-object-start duplicate-and-shift mode.
- The tool returned success:false with error: 'Refusing background curator patch for skill gcode-stacked-prints: the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation.'
- The suggested remediation is to run `hermes curator adopt gcode-stacked-prints` to opt the skill into curation.
- No patches were applied; the skill remains unchanged.

## Concepts
- skill curation
- skill patch
- G-code stacked prints
- absolute E M82
- relative E M83
- gap filling
- autonomous curation policy
- hermes curator adopt

## Files
- `references/stacked-gap-notes.md`

_Importance: 2 · Confidence: 1_
