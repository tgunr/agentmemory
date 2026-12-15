---
type: discovery
title: Explore AI provider and compaction directory structure
description: Listing files in app/src/ai/ via git ls-tree
resource: agentmemory://observation/obs_mt1hkylm_1e71468b33e0
tags: ["agent providers", "BYOP compaction", "prompt templates", "Rust module structure", "discovery"]
timestamp: 2026-08-20T12:18:15.463655+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 4
confidence: 1
---
# Summary

The agent inspected the file system using git ls-tree to map out the AI architecture. It confirmed the presence of both agent provider implementations and the BYOP (Bring Your Own Provider) compaction logic.

## Facts
- The directory app/src/ai/agent_providers/ contains Active AI specific implementation and prompt templates (Jinja2).
- The directory app/src/ai/byop_compaction/ exists and contains logic for algorithms, state, and token management.
- Agent providers include support for openai_compatible and active_ai.

## Concepts
- agent providers
- BYOP compaction
- prompt templates
- Rust module structure

## Files
- `app/src/ai/agent_providers/mod.rs`
- `app/src/ai/byop_compaction/mod.rs`
- `app/src/ai/agent_providers/active_ai/mod.rs`

_Importance: 4 · Confidence: 1_
