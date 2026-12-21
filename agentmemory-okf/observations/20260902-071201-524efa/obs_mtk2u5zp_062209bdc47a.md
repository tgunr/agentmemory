---
type: decision
title: Memory update: Hermes topology, pve.local LLM config, terminal.cwd change
description: Applied 3 replace/add operations to agent memory context store
resource: agentmemory://observation/obs_mtk2u5zp_062209bdc47a
tags: ["agent memory context", "Hermes gateway", "llama.cpp local LLM configuration", "decision"]
timestamp: 2026-09-02T12:33:08.049249+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

Three memory operations updated the agent's persistent context: replaced the Hermes 2-Mac gateway description and pve.local local LLM entry, and added a note about terminal.cwd default behavior. The memory store is now at 96% capacity with 14 entries. These entries preserve critical runtime topology, model configuration, and operational warnings for the agent.

## Facts
- Hermes 2-Mac: viewer=pro.local (GUI); agent runtime on mini.local (32GB); Gateway ~540MB on mini — do not kill; restart via launchctl
- LOCAL APFS /Volumes/AI,/Volumes/work accessible only via INTERACTIVE tab
- pve.local: llama.cpp server on 127.0.0.1:8080, CPU-only (-ngl 0 -t 48), n_ctx 131072, Qwen2.5-14B-Instruct q4_K_M (~9GB) from ~/models
- json_schema middleware patch applied (rewrites Hermes json_schema to json_object); Hermes gateway wired to local model via Custom endpoint
- Known issue: single-worker server can wedge on long generations causing Hermes timeout/fallback; speed ~3 tok/s CPU
- Default-profile terminal.cwd pin removed (2026-09): sessions anchor at launch dir; `hermes config get terminal.cwd` returns '.'; AGENTS.md injects when launched inside a repo
- Memory usage: 96% — 3,939/4,096 chars; entry_count: 14

## Concepts
- agent memory context
- Hermes gateway
- llama.cpp local LLM configuration

## Files
- `memory`

_Importance: 5 · Confidence: 1_
