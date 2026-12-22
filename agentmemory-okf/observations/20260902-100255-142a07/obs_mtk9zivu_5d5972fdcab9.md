---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create apple-mail batch rolled back
resource: agentmemory://observation/obs_mtk9zivu_5d5972fdcab9
tags: ["skill management", "description length constraint", "Apple Mail on-disk search", ".emlx parsing", "error"]
timestamp: 2026-09-02T15:53:15.350973+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the apple-mail skill because its 154-character description exceeded the 60-character limit used for system-prompt skill routing. The entire batch was rolled back with zero skills created. The detailed content about grep-searching ~/Library/Mail/V10/ .emlx files and parsing them must be moved into the skill body, leaving only a short one-sentence trigger-first description.

## Facts
- skill_manage create operation for skill 'apple-mail' (category: apple) failed
- Description was 154 characters; system-prompt budget is 60 characters (one sentence, trigger first, ends with period)
- Longer descriptions truncate to 57 chars + '...', destroying the routing signal
- Detail must be moved into the skill body; description stays short
- Batch aborted, all touched skills rolled back; completed_before_failure: 0
- Skill content covers on-disk Apple Mail search at ~/Library/Mail/V10/, .emlx parsing via read_emlx.py

## Concepts
- skill management
- description length constraint
- Apple Mail on-disk search
- .emlx parsing

## Files
- `~/Library/Mail/V10/`
- `~/.hermes/skills/apple/apple-mail/scripts/read_emlx.py`

_Importance: 4 · Confidence: 1_
