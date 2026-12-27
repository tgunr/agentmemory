---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create cad-pattern-classifier rejected, batch rolled back
resource: agentmemory://observation/obs_muldv4nf_7a51a0a9df7f
tags: ["skill management", "skill description constraints", "system-prompt budget", "skill routing", "error"]
timestamp: 2026-09-28T15:09:17.255748+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "cad-pattern-classifier" skill because its description field was 67 characters, exceeding the 60-character system-prompt budget. The system truncates oversized descriptions to 57 chars plus "...", which destroys routing signal integrity. The entire creation batch was aborted and all changes rolled back, so no skill was persisted.

## Facts
- Skill name: cad-pattern-classifier, category: software-development
- Description field: "Classify DXF patterns in batch. Non-destructive digests + previews." — 67 characters
- Constraint: new skill descriptions must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- System truncates longer descriptions to 57 chars + "...", destroying routing signal
- Error: operations[0] create failed; failed_index: 0; completed_before_failure: 0
- All touched skills rolled back, batch aborted
- Skill metadata: version 1.0.0, author davec, license MIT

## Concepts
- skill management
- skill description constraints
- system-prompt budget
- skill routing

_Importance: 5 · Confidence: 1_
