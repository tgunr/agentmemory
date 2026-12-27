---
type: Error
title: Skill create rejected: description exceeds 60-char budget
description: skill_manage create person-lookup-public-records (research) failed, batch rolled back
resource: agentmemory://observation/obs_mudwu29o_f8a56a4b1d17
tags: ["skill management", "description length constraint", "person lookup public records", "Tyler Odyssey portal fetch", "TDCJ BOP inmate search", "error"]
timestamp: 2026-09-23T09:38:10.807422+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A research skill for looking up US persons via public records was rejected because its 284-character description violated the 60-character system-prompt budget, and the entire batch was rolled back. The skill contains detailed lawful sourcing guidance (county courts, Tyler Odyssey, corrections, DPS) with strict rules against CAPTCHA bypass and fabrication; its detail must move into the skill body with a one-sentence, trigger-first description.

## Facts
- Attempted to create skill "person-lookup-public-records" (category: research) via skill_manage
- Failure: description was 284 chars; new skill descriptions must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying the routing signal
- Instruction: move detail into the skill body; batch aborted, all touched skills rolled back (failed_index: 0, completed_before_failure: 0)
- Skill body covers legal public-records person lookup: county court portals, Tyler Odyssey /Unsecured/, TDCJ/BOP, TX DPS conviction database (~$1/search, paid), manual clerk requests
- Golden rules: confirm identification before trusting a record; report unverifiable claims as "unverified — not disproven"; never fabricate; no CAPTCHA or login-wall bypass

## Concepts
- skill management
- description length constraint
- person lookup public records
- Tyler Odyssey portal fetch
- TDCJ BOP inmate search

_Importance: 5 · Confidence: 1_
