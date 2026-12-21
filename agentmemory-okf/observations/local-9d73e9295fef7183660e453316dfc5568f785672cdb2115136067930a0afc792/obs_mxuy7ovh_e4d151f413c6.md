---
type: Search
title: grep command_allowlist references in Hermes agent code
description: Searched approval/*.py and hermes_cli/config.py for command_allowlist
resource: agentmemory://observation/obs_mxuy7ovh_e4d151f413c6
tags: ["command allowlist", "approval system", "Hermes agent config", "search"]
timestamp: 2026-12-19T21:47:58.253169+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

Searched the Hermes agent codebase for all references to command_allowlist to understand how command approval and allowlist configuration are handled across floors.py and gate.py, including malformed input recovery and legacy string handling.

## Facts
- command_allowlist appears in approval/floors.py at lines 261 and 280 (docstrings about exact match or glob, and True when hold exact or matching glob)
- command_allowlist appears in approval/gate.py at lines 432, 447, 481, 483, 545, 548, 560, 563 covering profile-specific allowlists, hand-edited sync, canonical/legacy keys, malformed input warnings, and legacy string recovery
- grep exited with code 0, no error, status ok
- Working directory was ~/.hermes/hermes-agent

## Concepts
- command allowlist
- approval system
- Hermes agent config

## Files
- `approval/floors.py`
- `approval/gate.py`
- `hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
