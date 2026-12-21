---
type: discovery
title: Inspected imports and hermes binary resolution in gateway/run.py
description: grep of import statements and _resolve_hermes_bin in hermes gateway runner
resource: agentmemory://observation/obs_mun5dd9d_daad0296536f
tags: ["hermes gateway", "import inventory", "binary resolution", "subprocess spawning", "lazy imports with noqa E402", "discovery"]
timestamp: 2026-09-29T20:47:04.031093+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

The agent grepped /Users/davec/.hermes/hermes-agent/gateway/run.py to inventory its imports and locate the hermes binary resolution helper. The grep confirmed subprocess is not imported in the top import block, while _resolve_hermes_bin is defined at line 2949 and no _module_hermes_bin variant exists. This is a reconnaissance step for understanding how the gateway locates/spawns the hermes binary.

## Facts
- gateway/run.py imports stdlib modules: asyncio, concurrent.futures, dataclasses, json, logging, os, re, shlex, site, sys, signal, threading, time, traceback, collections.OrderedDict, contextvars (Context, copy_context), pathlib.Path, datetime, typing.
- "import subprocess" does NOT appear in the first 30 matching import lines of gateway/run.py.
- Internal imports include agent.async_utils (safe_schedule_threadsafe), agent.conversation_compression, agent.conversation_loop (INTERRUPT_WAITING_FOR_MODEL_PREFIX), agent.interrupt_compat (request_hard_interrupt), agent.turn_context (compression_made_progress), agent.session_activity (ActivityProvenance), hermes_cli.config (_is_ssh_remote_tilde_cwd, cfg_get), hermes_cli.fallback_config (pre_agent_fallback_notice), gateway.turn_executor (_UnboundedThreadExecutor).
- Late imports at line 1393 (agent.replay_cleanup.canonicalize_replay_history) and line 1432 (gateway.media_repair.tool_name_by_call_id) carry "# noqa: E402" markers.
- Line 2949 defines `def _resolve_hermes_bin() -> Optional[list[str]]:` — the only function matching the pattern; no `_module_hermes_bin` exists in the file.

## Concepts
- hermes gateway
- import inventory
- binary resolution
- subprocess spawning
- lazy imports with noqa E402

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 3 · Confidence: 1_
