---
type: Error
title: Ambiguous skill name 'session-transfer' blocked skill_view
description: Two skills match across local and external skills directories
resource: agentmemory://observation/obs_mupwilxs_a046dc5fbd1e
tags: ["skill_view", "ambiguous skill name", "skill directory collision", "categorized skill path", "error"]
timestamp: 2026-10-01T19:02:30.538032+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare name "session-transfer" but encountered an ambiguity error because two skills with that name exist in different directories: one in the local Hermes skills dir and one in an external knowledge volume. Both are located under a "rare" category. The system declined to auto-resolve the collision and instructed the user to specify the full relative path or rename one of the skills.

## Facts
- skill_view called with bare name "session-transfer" returned success: false
- Two matching skills found: /Users/davec/.hermes/skills/rare/session-transfer/SKILL.md and /Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md
- System refuses to guess and requires explicit categorized path (category/skill-name)
- Hint suggests renaming one colliding skill to make names unique

## Concepts
- skill_view
- ambiguous skill name
- skill directory collision
- categorized skill path

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md`

_Importance: 3 · Confidence: 1_
