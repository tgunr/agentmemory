---
type: Error
title: Memory replace failed for Hermes profile correction
description: post_tool_call hook, memory tool
resource: agentmemory://observation/obs_msaxvxzw_6244d3570099
tags: ["Hermes profiles", "PYTHONPATH isolation", "worktree testing", "OPENAI_BASE_URL", "EMBEDDING_PROVIDER=local", "iii-engine architecture", "Mac/PVE split", "error"]
timestamp: 2026-08-01T22:24:54.994982+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A memory replace operation tried to correct the Hermes profile list by removing the nonexistent 'cnc' profile, but failed because the memory tool expects old_text rather than old_string/new_string. The failed attempt's context exposes several Hermes development constraints: PYTHONPATH isolation for worktrees, hardcoded venv paths in the hermes wrapper, OpenRouter base URL and local embedding provider settings, and the Mac/PVE split for local model inference.

## Facts
- Memory replace failed: tool requires old_text parameter, not old_string/new_string
- Correction attempted: remove nonexistent 'cnc' from Hermes profile list
- 9 Hermes profiles exist: ai, cc, default, develop, ollama, personal, pveroot, ranch, shop
- PYTHONPATH leaks main install into worktree venvs; must unset before testing
- Hermes wrapper ~/.local/bin/hermes hardcodes main venv path
- OPENAI_BASE_URL should be /api/openrouter (not /api/gateway); EMBEDDING_PROVIDER=local for agentmemory
- Mac M4 is local-model box; PVE runs containers; Hermes on PVE uses Mac Ollama over LAN
- Engine architecture: iii-engine (3111/49134) + worker (dist/index.mjs via iii-exec) + viewer (3113)

## Concepts
- Hermes profiles
- PYTHONPATH isolation
- worktree testing
- OPENAI_BASE_URL
- EMBEDDING_PROVIDER=local
- iii-engine architecture
- Mac/PVE split

## Files
- `~/.hermes/profiles/`
- `~/.local/bin/hermes`
- `~/.hermes/hermes-agent/`
- `apps/desktop`

_Importance: 4 · Confidence: 1_
