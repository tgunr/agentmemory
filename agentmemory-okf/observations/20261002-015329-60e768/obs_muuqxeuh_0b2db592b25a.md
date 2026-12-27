---
type: CommandRun
title: Check YAML availability and project-* command registration in config
description: Verified both system and venv Python have PyYAML; confirmed project-detect/list/stats use system Python
resource: agentmemory://observation/obs_muuqxeuh_0b2db592b25a
tags: ["PyYAML availability", "hermes config.yaml", "project-detect", "project-list", "project-stats", "commandrun"]
timestamp: 2026-10-05T04:24:54.374610+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

Checked that both system and venv Python interpreters have PyYAML installed, and verified the three project-* skills are registered in the root config.yaml using system Python. The pu and topmem commands are not present in the root config. This supports the established 11-patch pattern where project-* commands use SYSPY.

## Facts
- SYSPY (/usr/bin/python3) has yaml available: True
- VENV (.venv/bin/python3) has yaml available: True
- Root config project-detect uses /usr/bin/python3
- Root config project-list uses /usr/bin/python3
- Root config project-stats uses /usr/bin/python3
- Root config does not define pu or topmem commands

## Concepts
- PyYAML availability
- hermes config.yaml
- project-detect
- project-list
- project-stats

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
