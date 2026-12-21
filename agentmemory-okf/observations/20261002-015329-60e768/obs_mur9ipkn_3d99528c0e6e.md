---
type: file_edit
title: Added interpreter warning blockquote to SKILL.md
description: Documentation note about Hermes venv path and required packages
resource: agentmemory://observation/obs_mur9ipkn_3d99528c0e6e
tags: ["SKILL.md documentation", "Hermes venv interpreter path", "environment install hash", "file_edit"]
timestamp: 2026-10-02T17:54:16.434211+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

A documentation patch was applied to SKILL.md to insert a warning blockquote after the Python script invocation example. The addition clarifies interpreter requirements (yaml, hermes_cli, agent.skill_commands), explains why only the Hermes venv works, and instructs users to re-resolve the versioned path after any Hermes upgrade. This is a routine docs edit with no code changes.

## Facts
- Modified /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md via patch tool
- Added a blockquote warning after the python3 command block explaining that only the Hermes venv has yaml, hermes_cli, and agent.skill_commands
- Warned that bare python3 and /usr/bin/python3 lack hermes_cli, and bare python3 fails on missing yaml
- Noted the interpreter path embeds a Hermes install hash and must be re-resolved after upgrades
- Suggested re-resolving with: ls ~/.hermes/installs/*/environments/*/venv/bin/python3
- Lint was skipped because no linter exists for .md files

## Concepts
- SKILL.md documentation
- Hermes venv interpreter path
- environment install hash

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 3 · Confidence: 1_
