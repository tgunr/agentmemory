---
type: CommandRun
title: Inspected /branch alias and system_prompt invalidation logic
description: Ran sed on commands.py and system_prompt.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_muwf0nux_c322e292addc
tags: ["CLI command aliases", "system prompt caching", "prompt invalidation after compression", "fail-open fallback", "commandrun"]
timestamp: 2026-10-06T08:27:02.982001+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

The agent inspected CLI command definitions and system prompt invalidation logic to confirm /branch is aliased as /fork and to understand how prompt caches are invalidated after compression events, including fail-open guards for plugin rendering.

## Facts
- The /branch command in hermes_cli/commands.py has alias ("fork",) with args_hint "[--here] [name]"
- build_system_prompt caches the assembled prompt on agent._cached_system_prompt and the static tier on agent._cached_system_prompt_static
- invalidate_system_prompt clears both caches, reloads memory from disk, and stashes the previous plugin snapshot as a fail-open fallback before clearing it
- reconstruct_static_prefix rebuilds the stable tier for stored prompts, memoizing failures per stored prompt to avoid redoing file I/O

## Concepts
- CLI command aliases
- system prompt caching
- prompt invalidation after compression
- fail-open fallback

## Files
- `~/.hermes/hermes-agent/hermes_cli/commands.py`
- `~/.hermes/hermes-agent/agent/system_prompt.py`

_Importance: 4 · Confidence: 1_
