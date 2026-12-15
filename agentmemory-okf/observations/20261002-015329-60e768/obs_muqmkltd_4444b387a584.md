---
type: CommandRun
title: Verify explicit python3 path in documentation
description: Diffing SKILL.md to ensure no bare 'python3' calls remain
resource: agentmemory://observation/obs_muqmkltd_4444b387a584
tags: ["absolute path vs relative path", "dependency management", "shell interpolation", "environment isolation", "commandrun"]
timestamp: 2026-10-02T07:11:53.711439+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The user verified that all command-line examples in the skill documentation now use the absolute path to the system python3 interpreter. This prevents environment conflicts where the Hermes toolchain's python3 lacks required dependencies like PyYAML.

## Facts
- Documentation was updated to replace bare `python3` with `/usr/bin/python3`
- Bare `python3` resolves to the Hermes toolchain which lacks PyYAML, breaking `apply_classify.py`
- Added warning about `--enable` flag behavior and dry-run necessity
- Grep confirmed no residual bare 'python3' invocations in $V/SKILL.md or $H/SKILL.md

## Concepts
- absolute path vs relative path
- dependency management
- shell interpolation
- environment isolation

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`
- `/home/user/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 5 · Confidence: 1_
