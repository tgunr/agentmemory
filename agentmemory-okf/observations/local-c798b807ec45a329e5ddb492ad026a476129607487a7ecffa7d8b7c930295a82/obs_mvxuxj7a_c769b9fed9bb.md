---
type: CommandRun
title: Search logs for session-transfer shadowing warnings
description: Investigating skill precedence issues in Hermes logs
resource: agentmemory://observation/obs_mvxuxj7a_c769b9fed9bb
tags: ["skill shadowing", "precedence hierarchy", "agent.skill_utils", "commandrun"]
timestamp: 2026-11-01T13:19:59.344924+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The user searched through Hermes logs to trace occurrences of 'session-transfer'. The logs reveal consistent warnings that the skill is being shadowed by other copies based on a specific precedence order.

## Facts
- The 'session-transfer' skill is repeatedly being shadowed by a higher-precedence copy.
- Precedence hierarchy is identified as: project > local > create_dir > external_dirs.
- Shadowed skill path: /Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md and /Users/davec/.hermes/shared-skills/rare/session-transfer/SKILL.md.

## Concepts
- skill shadowing
- precedence hierarchy
- agent.skill_utils

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/gateway.log`
- `/Volumes/alpha/sources/hermes-knowledge/skills/rare/session-transfer/SKILL.md`
- `/Users/davec/.hermes/shared-skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
