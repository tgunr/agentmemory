---
type: Error
title: skill_manage patch failed: old_string not found in local-llm-hermes-serving
description: operations[2] patch on skill 'local-llm-hermes-serving' could not match old_string
resource: agentmemory://observation/obs_mtk646dx_918e916da51a
tags: ["skill management", "patch old_string mismatch", "local LLM serving", "Hermes gateway", "llama.cpp CPU proxy", "error"]
timestamp: 2026-09-02T14:04:53.966241+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted a multi-operation update on the local-llm-hermes-serving skill, but the patch operation failed because the old_string could not be matched against the target file. The visible target content documents two failure modes for local LLMs with Hermes: context-window rejection (server underreports window, Hermes aborts agent init) and Hermes never switching to a healthy local server (misconfigured model selector or wrong config file). The operation also included write_file entries for a CPU-only llama.cpp reference doc and a FastAPI/httpx reverse proxy.

## Facts
- Skill name: local-llm-hermes-serving
- Failed operation: operations[2] (patch) — error: Could not find a match for old_string in the file
- Target file contains "Local LLM → Hermes serving" doc covering context-window rejection and Hermes-not-switching failure modes
- Context-window fix: declare true window via model.context_length in config.yaml
- Switching fix: set model: block in the config file the gateway actually reads, then re-init
- Two write_file operations attempted: references/cpu-llama-cpp-linux.md and llama_proxy.py (port 9091 proxy to llama.cpp 8080)

## Concepts
- skill management
- patch old_string mismatch
- local LLM serving
- Hermes gateway
- llama.cpp CPU proxy

## Files
- `local-llm-hermes-serving`
- `references/cpu-llama-cpp-linux.md`
- `llama_proxy.py`

_Importance: 5 · Confidence: 1_
