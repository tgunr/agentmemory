---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: person-lookup-public-records research skill failed at create step
resource: agentmemory://observation/obs_mudwuxmm_029ac6063741
tags: ["skill management", "description length constraint", "system-prompt budget", "batch rollback", "error"]
timestamp: 2026-09-23T09:38:51.452647+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A request to create the "person-lookup-public-records" research skill was rejected because its description field was 148 characters, far over the 60-character system-prompt budget. The entire batch was aborted and rolled back. The fix is to write a one-sentence, under-60-character description and place the detailed public-records lookup instructions in the skill body content instead.

## Facts
- Tool: skill_manage, action: create, category: research, skill name: person-lookup-public-records
- Error: Description was 148 characters; new skills must fit a 60-character system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying the routing signal
- System advice: move detail into the skill body; keep description short
- Batch aborted, all touched skills rolled back; failed_index: 0, completed_before_failure: 0

## Concepts
- skill management
- description length constraint
- system-prompt budget
- batch rollback

_Importance: 4 · Confidence: 1_
