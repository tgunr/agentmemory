---
type: FileRead
title: Read hermes_cli/update_cmd.py — update pipeline module
description: /Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py
resource: agentmemory://observation/obs_mt5hwh9h_240b6cf40bec
tags: ["module decomposition", "lazy import pattern", "sys.modules cache purge", "hermes update pipeline", "fileread"]
timestamp: 2026-08-23T07:38:17.568007+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Read the extracted update pipeline module that was decomposed out of hermes_cli/main.py. It manages Hermes self-updates including module cache purging after checkout changes, systemd gateway unit restarts, and lazy cross-module references to preserve the existing test patch surface.

## Facts
- File is a mechanical extraction from hermes_cli/main.py containing _cmd_update_impl, _cmd_update_check, and update-only helpers/constants.
- Uses lazy _m() reference to hermes_cli.main to route calls through main.py at call time, avoiding import cycles while preserving test monkeypatch surface on hermes_cli.main.
- Defines _UPDATE_RUNTIME_RELOAD_MODULES, _STALE_PURGE_PREFIXES, and _STALE_PURGE_PROTECTED for module cache management after checkout changes.
- Contains _purge_stale_hermes_modules() to evict stale Hermes modules after in-place checkout updates (related to 2026-08-20 field failure).
- Three closures (_print_items, _wait_for_service_active, _service_restart_sec) hoisted to module level; _restart_one_systemd_gateway_unit, _resolve_manage_cmd, _on_unit_timeout remain nested as they capture enclosing locals.
- main.py re-exports public names from this module (# noqa: F401) so argparse wiring and test patches still resolve on hermes_cli.main.

## Concepts
- module decomposition
- lazy import pattern
- sys.modules cache purge
- hermes update pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
