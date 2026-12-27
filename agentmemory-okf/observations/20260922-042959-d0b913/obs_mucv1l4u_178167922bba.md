---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: openwarp-providers skill not created; all touched skills rolled back
resource: agentmemory://observation/obs_mucv1l4u_178167922bba
tags: ["skill management", "description budget", "error"]
timestamp: 2026-09-22T16:00:16.442988+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The attempt to create the 'openwarp-providers' skill was rejected because its description exceeded the 60-character limit, causing the entire batch to roll back. The skill body itself was not saved; a retry with a shorter description (trigger first, one sentence, ending with a period) is needed.

## Facts
- skill_manage create for 'openwarp-providers' failed at operations[0].
- Description was 64 chars; new skills require ≤ 60 chars for the system-prompt budget.
- Batch aborted with completed_before_failure 0; no skills touched.
- Skill body content was prepared (OpenWarp BYOP/Kilo provider config, keychain, auth debugging).

## Concepts
- skill management
- description budget

_Importance: 4 · Confidence: 1_
