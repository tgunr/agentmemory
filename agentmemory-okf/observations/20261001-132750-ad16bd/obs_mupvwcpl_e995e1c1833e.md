---
type: CommandRun
title: Searched repo for roster restriction knobs and inspected list_profiles
description: Ran grep for roster/filter terms and viewed list_profiles in hermes_cli/profiles.py
resource: agentmemory://observation/obs_mupvwcpl_e995e1c1833e
tags: ["profile listing", "profile filtering", "hermes_cli", "Python", "commandrun"]
timestamp: 2026-10-01T18:45:12.150321+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Investigated whether roster restriction knobs exist in the hermes-agent codebase; grep revealed only generic "eligible" references, no assignee/worker/roster/kanban filtering mechanisms. Inspected list_profiles which enumerates all profiles (default + named) with optional lazy skill counting, using a pre-built alias map for efficiency and a standalone memo cache for API/webhook callers.

## Facts
- Command executed in ~/.hermes/hermes-agent on 2026-10-01T18:45:12.150321+00:00
- Repo-wide grep for assignee_roster, worker_profiles, roster_filter, kanban_profiles, eligible found no dedicated roster restriction knobs
- Multiple "eligible" references exist across hermes_cli modules (_early_recovery.py, anon_auth.py, cli_voice_mixin.py, codex_models.py, commands_platforms.py, config_defaults.py, curator.py)
- list_profiles defined at hermes_cli/profiles.py line 994, returns List[ProfileInfo] including default profile
- list_profiles supports lazy_skill_count parameter: True for polled API callers (deferred skill count), False for synchronous CLI/detail views
- Implementation iterates default home and named profile dirs, builds alias map once via build_alias_map() for performance
- _STANDALONE_MEMO cache referenced for webhook/api-server per-request profile serving to avoid re-parsing config.yaml

## Concepts
- profile listing
- profile filtering
- hermes_cli
- Python

## Files
- `hermes_cli/profiles.py`
- `hermes_cli/_early_recovery.py`
- `hermes_cli/anon_auth.py`
- `hermes_cli/cli_voice_mixin.py`
- `hermes_cli/codex_models.py`
- `hermes_cli/commands_platforms.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/curator.py`

_Importance: 4 · Confidence: 1_
