---
type: Search
title: Searched update_cmd.py for update/pull/fetch/git functions
description: hermes_cli update command workflow discovery
resource: agentmemory://observation/obs_mt5hwucj_8e70a36ac495
tags: ["hermes update command", "module reloading after git checkout", "config migration", "search"]
timestamp: 2026-08-23T07:38:34.527592+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

Searched update_cmd.py for update-related functions and git operations to understand the hermes update workflow. Found 225 matches across files with truncated output; the file contains functions for reloading runtime modules after checkout, checking/migrating config versions, refreshing dashboards, and formatting update failures. This reveals the update command's architecture of running in a pre-pull process and hot-reloading modules post-update.

## Facts
- Tool: search_files with pattern targeting update/pull/fetch/checkout/merge/switch/do_/run_ functions and git pull/reset/fetch calls
- Path: /Users/davec/.hermes/hermes-agent/hermes_cli, file_glob: update_cmd.py
- Total matches: 225; output truncated
- Matched functions include _reload_updated_runtime_modules, _run_config_check_fresh, _run_migrate_config_fresh, _finish_dashboard_update_cleanup, _print_update_completion, _format_update_failure_stage
- Code relates to "hermes update" keeping running in pre-pull Python process, reloading sys.modules after in-place checkout, config version check, migration, dashboard refresh
- Git checkout line found at line 1143

## Concepts
- hermes update command
- module reloading after git checkout
- config migration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 3 · Confidence: 1_
