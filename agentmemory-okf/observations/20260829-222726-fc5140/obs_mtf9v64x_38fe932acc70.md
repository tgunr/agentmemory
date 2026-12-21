---
type: Search
title: Profile and config.yaml references found in cli_commands_mixin.py
description: Search for HERMES_PROFILE, active_profile, profile_path, config.yaml in Hermes CLI mixin
resource: agentmemory://observation/obs_mtf9v64x_38fe932acc70
tags: ["CLI profile management", "config.yaml persistence", "hermes_cli profiles", "search"]
timestamp: 2026-08-30T03:51:01.325472+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A file search for profile and config.yaml patterns in cli_commands_mixin.py returned 50 matches across multiple code sections. The file shows that CLI commands like /export, /reasoning, and settings toggles persist state to config.yaml when --global is used, while session-scoped defaults apply otherwise. Active profile resolution falls back to "default" when no profile name is provided.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py
- Line 432: imports export_profile, get_active_profile_name from hermes_cli.profiles
- Line 444: export command uses get_active_profile_name() or "default" as profile name
- Lines 3509, 3559: error messages reference saving settings to config.yaml
- Lines 3567, 3594-3597: /reasoning --global persists effort to config.yaml; session scope is default
- Lines 3746-3747: --global persists agent.service_tier to config.yaml, parity with /model and /reasoning
- Lines 3903-3904: wake_word.enabled toggle writes to config.yaml for cross-session persistence
- Lines 73, 276: checkpoints can be enabled via config.yaml: { enabled: true }

## Concepts
- CLI profile management
- config.yaml persistence
- hermes_cli profiles

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 5 · Confidence: 1_
