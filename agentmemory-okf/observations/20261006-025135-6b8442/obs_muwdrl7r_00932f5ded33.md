---
type: discovery
title: Explored agent/ context and AGENTS.md handling modules
description: Ran ls+grep in /Users/davec/.hermes/hermes-agent to list context/prompt files and AGENTS.md references
resource: agentmemory://observation/obs_muwdrl7r_00932f5ded33
tags: ["AGENTS.md directory chain", "context file loading", "prompt builder", "contexto de proyecto", "discovery"]
timestamp: 2026-10-06T07:52:00.037495+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Investigated the hermes-agent codebase to identify modules responsible for context compression, prompt building, and AGENTS.md ingestion. Found a dedicated cluster of context/prompt files and confirmed AGENTS.md is treated as a primary project context source with directory-chain precedence (override > AGENTS.md > agents.md per dir, root-to-cwd ordering). This surfaces the core context-assembly logic relevant to how the agent loads project rules.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- 18 files matched context/prompt/instruction: coding_context.py, context_breakdown.py, context_compressor.py, context_compressor_summary.py, context_engine.py, context_file_sources.py, context_pin.py, context_references.py, delegation_context.py, learn_prompt.py, plan_prompt.py, prompt_builder.py, prompt_cache_boundary.py, prompt_cache_scope.py, prompt_caching.py, system_prompt.py, turn_context.py, turn_context_compaction.py
- AGENTS.md is referenced across many agent/*.py files including coding_context.py, prompt_builder.py, background_review.py, relay_runtime.py, runtime_cwd.py, search_policy.py, subdirectory_hints.py
- coding_context.py defines _CONTEXT_FILES = ("AGENTS.md", "CLAUDE.md", ".cursorrules")
- prompt_builder.py implements AGENTS.md directory chain from git root down to cwd, with AGENTS.override.md winning over AGENTS.md per directory, followed by CLAUDE.md and .cursorrules/.cursor/rules/*.mdc

## Concepts
- AGENTS.md directory chain
- context file loading
- prompt builder
- contexto de proyecto

## Files
- `/Users/davec/.hermes/hermes-agent/agent/coding_context.py`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_engine.py`
- `/Users/davec/.hermes/hermes-agent/agent/subdirectory_hints.py`

_Importance: 5 · Confidence: 1_
