---
type: CommandRun
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage batch aborted, all touched skills rolled back
resource: agentmemory://observation/obs_muldrb5y_6f661870130b
tags: ["skill management", "system prompt budget", "DXF pattern inspection", "commandrun"]
timestamp: 2026-09-28T15:06:19.073249+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill_manage tool attempted to register a new DXF pattern inspection skill, but the create operation was rejected because the supplied description (139 characters) far exceeds the 60-character limit enforced for system-prompt skill routing. Because the batch aborted at index 0, the subsequent write_file operation was also rolled back, so no changes persisted. The fix is to shorten the description to one sentence under 60 chars and place the full detail in the skill body.

## Facts
- Tool: skill_manage with two operations: create (category dxf, name dxf-pattern-inspection) and write_file
- Error: description is 139 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying the routing signal
- Detail must be moved into the skill body instead of the description field
- Batch aborted, failed_index: 0, completed_before_failure: 0 — all touched skills rolled back

## Concepts
- skill management
- system prompt budget
- DXF pattern inspection

_Importance: 4 · Confidence: 1_
