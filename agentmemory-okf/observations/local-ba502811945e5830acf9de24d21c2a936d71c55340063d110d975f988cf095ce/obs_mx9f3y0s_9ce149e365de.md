---
type: CommandRun
title: skill_view returns cached visual-design skill
description: post_tool_call hook output for skill_view tool
resource: agentmemory://observation/obs_mx9f3y0s_9ce149e365de
tags: ["skill caching", "deduplication", "SKILL.md", "visual-design", "commandrun"]
timestamp: 2026-12-04T20:10:01.084108+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 2
confidence: 1
---
# Summary

The skill_view tool was invoked for the "visual-design" skill and returned a cached/unchanged result. Because the skill was already loaded earlier in the conversation, the system deduplicated the response and did not re-return the full content, avoiding redundant context injection while confirming the skill remains valid.

## Facts
- Tool: skill_view with input name "visual-design"
- Status: ok, no error, duration 467ms
- Result: status "unchanged", dedup true, content_returned false, file "SKILL.md"
- Message indicates skill content was already loaded earlier and is still current; full content not re-returned

## Concepts
- skill caching
- deduplication
- SKILL.md
- visual-design

## Files
- `SKILL.md`

_Importance: 2 · Confidence: 1_
