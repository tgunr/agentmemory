---
type: CommandRun
title: Config cache primitives and _cached_system_prompt reuse investigation
description: sed view of tui_gateway/server.py plus grep for _cached_system_prompt across agent package
resource: agentmemory://observation/obs_muwev14e_dcabb6b7345f
tags: ["config caching", "system prompt caching", "prompt inheritance/reuse", "atomic config write", "commandrun"]
timestamp: 2026-10-06T08:22:40.234515+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Inspected the config read/write primitives (_load_cfg_raw/_load_cfg/_save_cfg) in tui_gateway/server.py and searched for _cached_system_prompt usage to determine whether the system prompt is rebuilt or reused. Results show the prompt cache is initialized None, can be inherited from a parent agent (background_review), and conversation_compression either reuses the cached value or rebuilds via _build_system_prompt when unset.

## Facts
- _load_cfg_raw() reads config.yaml exactly as written, cache keyed on resolved path signature (_cfg_cache, _cfg_sig, _cfg_path), guarded by _cfg_lock
- _load_cfg() returns effective user config (overlay + ${VAR} expansion + model-key canon), fail-open to {}, never passed to _save_cfg
- _save_cfg() writes cfg back via hermes_cli.config.atomic_config_replace and updates _cfg_cache/_cfg_path/_cfg_sig
- _cached_system_prompt initialized to None in agent/agent_init.py:596-597 alongside _cached_system_prompt_static
- _cached_system_prompt reset in agent/agent_runtime_helpers.py:2379, copied from parent agent in agent/background_review.py:1015
- Read in agent/chat_completion_helpers.py:1770,1780,2246 and agent/codex_runtime.py:492
- agent/conversation_compression.py:1507 reuses _cached_system_prompt or falls back to _build_system_prompt; line 1704 sets it; lines 3170-3173 check/return it
- Also referenced in agent/compression_facade.py:38-39 and agent/conversation_compression_manual.py:65

## Concepts
- config caching
- system prompt caching
- prompt inheritance/reuse
- atomic config write

## Files
- `tui_gateway/server.py`
- `agent/agent_init.py`
- `agent/agent_runtime_helpers.py`
- `agent/background_review.py`
- `agent/chat_completion_helpers.py`
- `agent/codex_runtime.py`
- `agent/compression_facade.py`
- `agent/conversation_compression_manual.py`
- `agent/conversation_compression.py`

_Importance: 5 · Confidence: 1_
