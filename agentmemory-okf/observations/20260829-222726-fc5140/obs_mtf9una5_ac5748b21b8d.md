---
type: Search
title: Searched for HERMES_PROFILE active profile resolver in CLI source
description: grep across hermes_cli/*.py for active_profile and HERMES_PROFILE references
resource: agentmemory://observation/obs_mtf9una5_ac5748b21b8d
tags: ["HERMES_PROFILE", "profile resolver", "environment variable configuration", "CLI configuration", "search"]
timestamp: 2026-08-30T03:50:36.879100+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Searched the Hermes CLI Python source for the active profile resolver mechanism. Results show HERMES_PROFILE is referenced across 10 files, with the primary resolution logic appearing in config.py (env var declaration), kanban_db.py (profile override and assignment), and kanban.py (env fallback chain HERMES_PROFILE_NAME then HERMES_PROFILE). This establishes where profile selection and override behavior is implemented.

## Facts
- 10 files matched the search: _startup_fast.py, active_sessions.py, banner.py, cli_commands_mixin.py, config.py, dump.py, gateway.py, kanban_db.py, kanban_decompose.py, kanban_specify.py
- config.py line 224 lists HERMES_PROFILE among environment variables; line 192 documents HERMES_HOME/HERMES_PROFILE/HERMES_CONFIG
- kanban_db.py line 10842 sets env["HERMES_PROFILE"] = profile_arg; line 10769 references _apply_profile_override via HERMES_PROFILE
- kanban_decompose.py line 166 and kanban_specify.py line 136 read os.environ.get("HERMES_PROFILE")
- kanban.py line 1172 iterates env tuple ("HERMES_PROFILE_NAME", "HERMES_PROFILE") for resolution
- Command exit code was 0 with no errors

## Concepts
- HERMES_PROFILE
- profile resolver
- environment variable configuration
- CLI configuration

## Files
- `hermes_cli/config.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban_decompose.py`
- `hermes_cli/kanban_specify.py`
- `hermes_cli/kanban.py`
- `hermes_cli/_startup_fast.py`
- `hermes_cli/active_sessions.py`
- `hermes_cli/banner.py`
- `hermes_cli/cli_commands_mixin.py`
- `hermes_cli/dump.py`
- `hermes_cli/gateway.py`

_Importance: 5 · Confidence: 1_
