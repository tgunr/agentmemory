---
type: Error
title: skill_manage patch on carltoncrafted-website rejected: SKILL.md not loaded
description: Post-tool-call observation of failed background curator patch
resource: agentmemory://observation/obs_mxm2fyki_4d36ff339787
tags: ["skill_manage", "background curator patch", "SKILL.md read-before-write", "error"]
timestamp: 2026-12-13T16:36:26.946373+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A skill_manage patch targeting carltoncrafted-website failed because the curator requires SKILL.md to be loaded via skill_view in the current review turn before any write. The entire batch was rolled back with no operations completed. The caller must retrieve current content with skill_view, then resubmit the patch using that content to satisfy the read-before-write requirement.

## Facts
- Tool: skill_manage, action: patch, skill: carltoncrafted-website
- Error: refusing background curator patch because current SKILL.md content was not loaded in this review turn
- Required: call skill_view(name) for SKILL.md before retrying the write using the content just returned
- Batch aborted; all touched skills rolled back; completed_before_failure: 0; _read_before_write_required: true
- old_string: "Real photos beat generated ones — swap a `cat-*.jpg` the moment a real product shot exists."
- new_string appended shop equipment (XTool P3 laser, Eufy UV1 UV printer, CNC router, PrusaSlicer) and product personalization rules
- Duration: 93ms; is_error: true; task_id: 7fa53a11-7be0-4f9d-a106-71a1323d267c

## Concepts
- skill_manage
- background curator patch
- SKILL.md read-before-write

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
