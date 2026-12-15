---
type: Search
title: Search for agent context and system prompt patterns
description: Searching for files related to AGENTS.md, context files, and prompt building
resource: agentmemory://observation/obs_mto5om3m_727a1a12d733
tags: ["system prompt block", "context files", "memory providers", "toolset loading", "AGENTS.md", "SOUL.md", "search"]
timestamp: 2026-09-05T09:03:52.541645+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 6
confidence: 1
---
# Summary

The search identified the architecture for system prompt construction and how the agent handles context files like AGENTS.md. It revealed that various memory plugins implement their own `system_prompt_block` and that there are mechanisms to skip loading context files or memory during specific tasks.

## Facts
- Identified multiple locations of `system_prompt_block` across memory plugins (supermemory, mem0, byterover, honcho).
- `AGENTS.md` is a recurring context file used for agent instructions and surface rules.
- `skip_context_files` and `skip_memory` parameters are used in `curator.py`, `delegate_tool.py`, and `scheduler.py` to bypass certain context loading.
- Toolsets are loaded via `_load_enabled_toolsets` in `tui_gateway` modules.
- Context files include `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `TOOLS.md`, and `BOOTSTRAP.md`.

## Concepts
- system prompt block
- context files
- memory providers
- toolset loading
- AGENTS.md
- SOUL.md

## Files
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/agent/memory_provider.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/plugins/memory/honcho/__init__.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
