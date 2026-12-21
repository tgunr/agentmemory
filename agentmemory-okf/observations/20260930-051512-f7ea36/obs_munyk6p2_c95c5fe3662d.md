---
type: CommandRun
title: Inspect server.py imports and status_bar references
description: Grep imports in tui_gateway/server.py and status_bar usages in hermes_cli
resource: agentmemory://observation/obs_munyk6p2_c95c5fe3662d
tags: ["module import surface", "noqa F401 split modules", "status bar rendering", "Hermes home resolution", "codebase exploration", "commandrun"]
timestamp: 2026-09-30T10:24:10.978206+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

Exploratory grep of the Hermes agent codebase examined the import surface of tui_gateway/server.py and the status bar mixin. It confirmed that server.py holds module-level Hermes home state at import time and that several imports are intentionally unused-but-preserved for split modules. The search for status_bar field validation in hermes_cli/config.py returned nothing, indicating validation lives elsewhere.

## Facts
- Command ran: cd ~/.hermes/hermes-agent && sed -n '1,40p' tui_gateway/server.py | grep -n "import"; grep for get_hermes_home, ^import json, ^import contextlib; then grep -rn "status_bar" hermes_cli/cli_status_bar_mixin.py and status field defs in hermes_cli/config.py
- tui_gateway/server.py top-level imports include atexit, concurrent.futures, contextlib, contextvars, copy, hashlib, importlib, inspect, json, logging, os, queue, re, subprocess, sys, threading, time, uuid, datetime/timezone, pathlib.Path, typing (Any, Callable, NamedTuple, Optional)
- server.py imports from agent.secret_scope (build_profile_secret_scope, reset_secret_scope, set_secret_scope), hermes_constants, hermes_cli.env_loader (load_hermes_dotenv), utils (file_signature, is_truthy_value), hermes_state_ids (new_session_id), tools.environments.local (hermes_subprocess_env), agent.fast_mode (STATIC_TIERS), agent.replay_cleanup (canonicalize_replay_history), agent.reasoning_effort (clamp_effort, route_supported_efforts), agent.compaction_display, agent.skill_commands, agent.conversation_loop (INTERRUPT_WAITING_FOR_MODEL_PREFIX), tui_gateway.git_probe, tui_gateway._env (env_float, env_int)
- server.py has module-level _hermes_home = _HERMES_HOME_AT_IMPORT = get_hermes_home() at line 52; get_hermes_home used at lines 229 (bin dir), 1250 (override), 3279 (cache/pet-gen), 3363 (spawn-trees)
- Multiple imports carry noqa: F401 comments noting they are needed by split modules (inspect, timezone, Callable, secret_scope, compaction_display, skill_commands, INTERRUPT_WAITING_FOR_MODEL_PREFIX)
- hermes_cli/cli_status_bar_mixin.py contains _status_bar_context_style(percent_used) at line 46, references _get_status_bar_snapshot, and i18n keys like cli.status_bar.vim_insert, vim_replace, vim_normal, battery_none
- No status-bar-related field-validation definitions matched in hermes_cli/config.py
- command exited 0 with no errors

## Concepts
- module import surface
- noqa F401 split modules
- status bar rendering
- Hermes home resolution
- codebase exploration

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_status_bar_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 2 · Confidence: 1_
