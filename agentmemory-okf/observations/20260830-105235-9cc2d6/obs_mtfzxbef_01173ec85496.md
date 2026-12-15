---
type: CommandRun
title: Search for profile and config resolution logic
description: Investigating how Hermes identifies active profiles and resolves config paths
resource: agentmemory://observation/obs_mtfzxbef_01173ec85496
tags: ["profile management", "configuration resolution", "Python profile discovery", "commandrun"]
timestamp: 2026-08-30T16:00:31.475674+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The agent searched `hermes_cli/profiles.py` to locate the implementation details for profile management. The grep results identify the specific functions responsible for determining the active profile and how the path to `config.yaml` is constructed within a profile directory.

## Facts
- Active profile name is determined by `get_active_profile_name()` at line 2030.
- Active profile retrieval is handled by `get_active_profile()` at line 1990.
- Config files include `config.yaml`, `.env`, `SOUL.md`, `MEMORY.md`, and `USER.md`.
- Profile configuration path is typically resolved using `profile_dir / "config.yaml"`.

## Concepts
- profile management
- configuration resolution
- Python profile discovery

## Files
- `~/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 5 · Confidence: 1_
