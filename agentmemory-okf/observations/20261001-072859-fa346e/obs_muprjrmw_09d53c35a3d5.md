---
type: conversation
title: User requests explanation of option B before deciding separator delivery
description: PrusaSlicer plugin API limitation: cannot enumerate/bounds/move existing objects
resource: agentmemory://observation/obs_muprjrmw_09d53c35a3d5
tags: ["PrusaSlicer plugin API", "Macro Language separator", "print profile", "separator layer", "object-start layer detection", "conversation"]
timestamp: 2026-10-01T16:43:26.496662+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The clarify tool presented four approaches for delivering a separator layer in PrusaSlicer given the plugin API cannot inspect existing objects. The user did not choose yet and instead asked for an explanation of option B (Macro Language separator installed into print profile, no geometry) before being asked again.

## Facts
- Question asked: how to deliver separator layer given plugin API cannot read existing objects
- Four options presented: (A) plugin adds new thin plate object user aligns manually, (B) plugin installs Macro Language separator into print profile detecting object-start layers at slice time (no geometry), (C) keep Cura post-processor MultiboardGapFill.py, (D) extend API with upstream in-tree separator feature
- User response: "Explain B, I dont understand what it does\nThen ask again"
- Outcome: submitted; user wants explanation of option B then re-ask

## Concepts
- PrusaSlicer plugin API
- Macro Language separator
- print profile
- separator layer
- object-start layer detection

_Importance: 5 · Confidence: 1_
