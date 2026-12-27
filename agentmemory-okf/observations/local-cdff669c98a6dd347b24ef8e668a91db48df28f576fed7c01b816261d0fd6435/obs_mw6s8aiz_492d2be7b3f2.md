---
type: CommandRun
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage batch create 'quicklook-extensions' in macos category
resource: agentmemory://observation/obs_mw6s8aiz_492d2be7b3f2
tags: ["skill_manage", "Quick Look extension debugging", "macOS", "commandrun"]
timestamp: 2026-11-07T19:14:18.053298+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Attempted to create a macOS skill named quicklook-extensions plus two Swift helper scripts. The create was rejected because the skill description exceeded the 60-character index limit (151 chars). The entire batch rolled back, so no skill or file writes were committed. The skill body contains guidance on diagnosing Quick Look extension failures using process logs rather than qlmanage.

## Facts
- Skill 'quicklook-extensions' create failed because description was 151 chars; skill index limit is 60 chars
- Index description must be one sentence, trigger first, end with a period, and not repeat the category name
- Batch aborted and all touched skills rolled back; completed_before_failure: 0
- Two write_file operations (scripts/qlthumb.swift and scripts/checkext.swift) were also rolled back
- Skill content covers Quick Look extension debugging on macOS 26+, favoring process logs over qlmanage

## Concepts
- skill_manage
- Quick Look extension debugging
- macOS

## Files
- `scripts/qlthumb.swift`
- `scripts/checkext.swift`

_Importance: 5 · Confidence: 1_
