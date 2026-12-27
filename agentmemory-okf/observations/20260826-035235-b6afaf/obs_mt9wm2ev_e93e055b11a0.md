---
type: Error
title: Skill 'mlx-serve' not found in references/index.md
description: skill_view lookup failed for mlx-serve skill
resource: agentmemory://observation/obs_mt9wm2ev_e93e055b11a0
tags: ["skill_view", "skill registry lookup", "skill management", "error"]
timestamp: 2026-08-26T09:41:10.709457+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The skill_view tool attempted to look up the 'mlx-serve' skill definition in references/index.md, but the skill was not registered or present in the index. The response returned success=false with an explicit error message, a list of available skills, and a hint to use skills_list for the full catalog. This indicates mlx-serve is either missing, misnamed, or not yet added to the available skills.

## Facts
- Tool skill_view queried references/index.md for skill name 'mlx-serve'
- Result: success false, error "Skill 'mlx-serve' not found."
- Available skills returned include agents-sdk, cloudflare, computer-use, durable-objects, hermes-slash-command-dispatch, macos-computer-use, parked-mode, session-discipline, terminal-tool-selection, and others
- Hint suggests using skills_list to see all available skills

## Concepts
- skill_view
- skill registry lookup
- skill management

## Files
- `references/index.md`

_Importance: 2 · Confidence: 1_
