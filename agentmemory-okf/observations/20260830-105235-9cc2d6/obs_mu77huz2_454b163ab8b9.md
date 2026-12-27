---
type: FileRead
title: Read skill_commands.py scan_skill_commands and get_skill_commands
description: agent/skill_commands.py lines 366-445
resource: agentmemory://observation/obs_mu77huz2_454b163ab8b9
tags: ["skill command scanning", "atomic publish pattern", "platform-scoped cache", "profile home resolution", "fileread"]
timestamp: 2026-09-18T17:02:14.028158+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Read the tail of skill_commands.py covering the scan and lookup functions. The scan builds into a local map before a single locked publish, and lookup rescans when platform or profile home changes, preserving per-platform disabled-skill views.

## Facts
- scan_skill_commands() builds a local commands dict and publishes once under _publish_lock to avoid overlapping scans colliding on already-published slugs (#74574)
- Resolves platform and home at call time via _resolve_skill_commands_platform() and _resolve_skill_commands_home()
- Disabled skill names fetched from tools.skills_tool._get_disabled_skill_names()
- Precedence order: project skills > local skills > external skills
- skills_dir resolved at call time (not import time) to support multiplexed profile scope (#67277)
- Publish step assigns _skill_commands, _skill_commands_platform, _skill_commands_home together under lock to prevent stale platform tag leak (#14536)
- get_skill_commands() rescans when current platform or home differs from cached tags

## Concepts
- skill command scanning
- atomic publish pattern
- platform-scoped cache
- profile home resolution

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 4 · Confidence: 1_
