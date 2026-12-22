---
type: file_edit
title: Patch svg-cut-screen skill with SVG parsing validation note
description: skill_manage tool applied one patch operation to skill "svg-cut-screen"
resource: agentmemory://observation/obs_mx9kbb5i_48998a51e2ad
tags: ["SVG path parsing", "svgelements library", "skill management / patch", "compact arc syntax", "file_edit"]
timestamp: 2026-12-04T22:35:42.774517+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the svg-cut-screen skill, adding a caution that the svgelements library may silently discard malformed trailing SVG path tokens and recommending that unsupported compact arc syntax be marked unverified instead of treated as a confirmed defect. The existing requirement to parse geometry with reify=True and on_error='raise' was preserved. The patch applied successfully with no errors.

## Facts
- Tool: skill_manage, action: patch, skill name: svg-cut-screen
- Added note: svgelements can silently discard malformed trailing text even with on_error='raise'; mark unsupported compact arc syntax unverified rather than claiming a defect
- Retained instruction: parse transformed shape geometry with svgelements.SVG.parse(..., reify=True, on_error='raise')
- Operation succeeded: operations_applied=1, task_id=sa-1-b0c456e1

## Concepts
- SVG path parsing
- svgelements library
- skill management / patch
- compact arc syntax

## Files
- `svg-cut-screen`

_Importance: 5 · Confidence: 1_
