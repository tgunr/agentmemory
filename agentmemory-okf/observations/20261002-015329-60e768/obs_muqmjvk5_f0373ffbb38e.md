---
type: file_edit
title: Fix classify skill to use /usr/bin/python3 explicitly
description: SKILL.md updated to avoid Hermes toolchain python3 lacking PyYAML
resource: agentmemory://observation/obs_muqmjvk5_f0373ffbb38e
tags: ["Python interpreter resolution", "PyYAML dependency", "Hermes toolchain", "classify skill", "file_edit"]
timestamp: 2026-10-02T07:11:19.676707+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

The classify skill documentation was patched to invoke the classifier script with the explicit absolute path `/usr/bin/python3` instead of bare `python3`. The bare command resolves to the Hermes toolchain interpreter, which lacks PyYAML and breaks apply_classify.py. The note documents this pitfall for future maintainers.

## Facts
- File modified: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md
- Changed command from `python3` to `/usr/bin/python3` for running classify.py
- Reason: bare `python3` resolves to Hermes toolchain which has no PyYAML, breaking apply_classify.py
- Added explanatory note in the skill documentation about the Hermes toolchain issue

## Concepts
- Python interpreter resolution
- PyYAML dependency
- Hermes toolchain
- classify skill

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
