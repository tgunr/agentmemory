---
type: Error
title: Cross-profile write blocked by soft guard
description: Patch attempt on SKILL.md blocked due to profile mismatch between 'default' and 'develop'
resource: agentmemory://observation/obs_mt4ixbvf_b89b0e1c3626
tags: ["cross-profile write guard", "Hermes profiles", "slash command dispatch documentation", "守卫机制", "error"]
timestamp: 2026-08-22T15:19:10.680493+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The agent attempted to patch SKILL.md to expand documentation on Hermes slash command dispatch, including root causes for unsupported type errors and missing quick_commands in profiles. The operation was blocked by a soft guard because the file belongs to the 'default' profile while the agent operates under the 'develop' profile. User confirmation or the cross_profile=True flag is required to proceed.

## Facts
- Target file: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- File belongs to Hermes profile 'default'
- Agent is running under profile 'develop'
- Guard blocks editing another profile's skills without explicit user confirmation
- Bypass requires retrying with cross_profile=True parameter
- Patch content added root cause #1 about type: slash being invalid and root cause #2 about quick_commands not defined in active profile

## Concepts
- cross-profile write guard
- Hermes profiles
- slash command dispatch documentation
- 守卫机制

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 4 · Confidence: 1_
