---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: hermes-ui skill batch rolled back by skill_manage
resource: agentmemory://observation/obs_mu9iu9z9_7517b8fc1d48
tags: ["skill management", "description length constraint", "Hermes UI extensions", "system-prompt budget", "skill routing signal", "error"]
timestamp: 2026-09-20T07:55:21.474686+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "hermes-ui" skill because its 126-character description exceeded the 60-character system-prompt budget. The system requires descriptions to be a single sentence starting with the trigger and ending with a period; longer text is truncated to 57 chars plus ellipsis, which destroys the routing signal. All operations in the batch were rolled back, and the fix is to move the detailed Hermes UI extension content into the skill body instead of the description.

## Facts
- Skill "hermes-ui" creation failed: description is 126 chars, exceeding the 60-char system-prompt budget
- New skill descriptions must be one sentence, trigger first, and end with a period
- Descriptions longer than 60 chars are truncated to 57 chars + "...", destroying the routing signal
- Detailed content must be moved into the skill body, not the description field
- Batch was aborted and all touched skills were rolled back
- Skill category: software-development
- Content covers Hermes desktop plugins, TUI status bar segments, and tui_gateway payload fields

## Concepts
- skill management
- description length constraint
- Hermes UI extensions
- system-prompt budget
- skill routing signal

## Files
- `references/desktop-plugins.md`
- `references/tui-gateway-changes.md`

_Importance: 4 · Confidence: 1_
