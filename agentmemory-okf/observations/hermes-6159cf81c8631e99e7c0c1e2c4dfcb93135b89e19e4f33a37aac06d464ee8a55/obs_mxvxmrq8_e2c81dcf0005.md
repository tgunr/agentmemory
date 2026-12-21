---
type: conversation
title: AgentMemory configuration for Hermes develop profile
description: Hermes agent memory setup, plugin wiring, and backend endpoints
resource: agentmemory://observation/obs_mxvxmrq8_e2c81dcf0005
tags: ["AgentMemory", "Hermes profile configuration", "memory provider plugin", "iii engine backend", "conversation"]
timestamp: 2026-12-20T14:19:28Z
source: agentmemory
session_id: hermes-6159cf81c8631e99e7c0c1e2c4dfcb93135b89e19e4f33a37aac06d464ee8a55
importance: 5
confidence: 1
---
# Summary

The conversation explains how AgentMemory is wired for the Hermes develop profile: the native agentmemory plugin v0.9.36 provides memory_save/search/recall tools, defaults to localhost:3111, and uses profile-scoped project/agentId/session IDs. An older agentmemory_observer plugin is also enabled, creating a second write path to the same local backend. The iii engine backend runs from /Volumes/AI/agentmemory/iii-config.yaml on ports 3111-3113.

## Facts
- memory.provider is set to agentmemory in ~/.hermes/profiles/develop/config.yaml
- Native plugin agentmemory v0.9.36 installed at ~/.hermes/profiles/develop/plugins/agentmemory/
- Provider tools: memory_save, memory_search, memory_recall, plus automatic turn capture and prefetch
- Endpoint defaults to http://localhost:3111; no agentmemory.json or AGENTMEMORY_URL set; secret from AGENTMEMORY_SECRET in profile .env via Hermes secret scope
- Scope is profile-scoped: project Work, cwd /Users/davec/Work, agentId hermes-0589b57b..., session hermes-6159cf81...
- Old MCP server agentmemory is disabled (enabled: false), previously pointed at 10.1.2.1:3111 and failed on missing standalone.mjs
- agentmemory_observer plugin is enabled and POSTs tool calls to 127.0.0.1:3111; debug log at ~/.hermes/agentmemory_observer_debug.log, session local-f1484e...
- Two write paths are live: native provider and legacy observer
- Backend is iii engine running /Volumes/AI/agentmemory/iii-config.yaml (pid 15343); API on 127.0.0.1:3111, stream 3112, viewer UI 3113
- memory_search returns empty because provider only came online this morning and nothing saved under new profile-scoped (project, agentId) yet

## Concepts
- AgentMemory
- Hermes profile configuration
- memory provider plugin
- iii engine backend

## Files
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/develop/plugins/agentmemory/`
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 5 · Confidence: 1_
