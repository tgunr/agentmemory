---
type: file_edit
title: Patched art-sheet-splitting skill with lettering counter preservation
description: skill_manage post_tool_call result for task 0512ceb7-34b3-4f7d-84b0-8e0263fa5e56
resource: agentmemory://observation/obs_mxind5es_f156b109346b
tags: ["image background removal", "flood fill", "feathered alpha", "lettering counter preservation", "art-sheet-splitting", "file_edit"]
timestamp: 2026-12-11T07:11:03.076083+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A patch was applied to the art-sheet-splitting skill via skill_manage. The new content adds background-removal guidance for preserving lettering counters, a band-based white-clearing algorithm with feathered alpha, and an effective-resolution reporting step. The operation completed successfully with no errors.

## Facts
- Tool: skill_manage, action: patch, skill name: art-sheet-splitting
- Added guidance: lettering keeps counters after background removal; flood fill from outside cannot reach enclosed white inside letters (o, e, a, p, D)
- Added method: find name band as bottom-most dark row band separated from animal by a gap; clear white only inside that band with feathered alpha = clip((255 - v) * 255 // 55)
- Warning: never clear enclosed white globally; eye highlights and white fur are enclosed whites too
- Added item: state the effective resolution; check over magenta before reporting
- Result: success true, 1 operation applied, status ok, duration 97ms

## Concepts
- image background removal
- flood fill
- feathered alpha
- lettering counter preservation
- art-sheet-splitting

## Files
- `art-sheet-splitting`

_Importance: 5 · Confidence: 1_
