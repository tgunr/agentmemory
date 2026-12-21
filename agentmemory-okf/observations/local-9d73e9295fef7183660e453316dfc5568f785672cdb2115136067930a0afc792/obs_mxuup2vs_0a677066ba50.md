---
type: CommandRun
title: Probe environment for amazon-access skill and uv
description: Checking existence of amazon-access scripts, uv binary, and venv directories
resource: agentmemory://observation/obs_mxuup2vs_0a677066ba50
tags: ["amazon-access", "uv", "Python virtual environments", "environment discovery", "Hermes skills", "commandrun"]
timestamp: 2026-12-19T20:09:31.096853+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 2
confidence: 1
---
# Summary

The agent probed the local environment to locate an amazon-access skill script and supporting directories. It confirmed uv is available via Homebrew and ~/.venvs exists, but neither the amazon-access skill directory nor its scripts are present, indicating the integration is not yet installed or must be located elsewhere.

## Facts
- uv binary found at /opt/homebrew/bin/uv
- Directory /Users/davec/.venvs exists
- ~/.hermes/skills/integrations/amazon-access/scripts/amazon-access does not exist (no output)
- ~/.hermes/amazon-access does not exist or is empty (no output)
- Command exited with code 0 in 766 ms

## Concepts
- amazon-access
- uv
- Python virtual environments
- environment discovery
- Hermes skills

## Files
- `~/.hermes/skills/integrations/amazon-access/scripts/amazon-access`
- `/Users/davec/.venvs`
- `~/.hermes/amazon-access`
- `/opt/homebrew/bin/uv`

_Importance: 2 · Confidence: 1_
