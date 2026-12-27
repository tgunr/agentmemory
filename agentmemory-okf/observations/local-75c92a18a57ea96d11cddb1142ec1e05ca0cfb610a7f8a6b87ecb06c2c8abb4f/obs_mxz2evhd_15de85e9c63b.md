---
type: CommandRun
title: Inspected deferred tool logic in prompt_builder.py
description: Grep in Hermes agent repo for tool_search, threshold_pct, and deferred references
resource: agentmemory://observation/obs_mxz2evhd_15de85e9c63b
tags: ["deferred tool loading", "tool_search", "tool_call bridge", "prompt_builder.py", "Hermes agent", "commandrun"]
timestamp: 2026-12-22T18:56:36.577330+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A grep of prompt_builder.py located the implementation and documentation for deferred tool handling. The code shows how deferred tool names are combined with direct tools and how prompt text is augmented to route those names through the tool_call bridge.

## Facts
- Command ran from /home/davec/.hermes/hermes-agent and searched agent/prompt_builder.py with grep for tool_search, threshold_pct, and deferred, limited to head -30; exit code was 0.
- prompt_builder.py line 617 shows a deferred_tool_names parameter typed frozenset[str] | set[str] with default frozenset().
- Lines 623-629 explain deferred tools reached through the tool_call bridge and count as available; a direct call to a deferred name is rejected as an unknown tool; deferred is computed as set(deferred_tool_names) - direct, and names = direct | deferred.
- Line 652 builds bridged = [name for name in named if name in deferred] and appends a note telling the model to call those names through the tool_call bridge because they are deferred behind tool search.
- Line 684 notes that the cron local-only delivery caveat lives in cronjob_manage's deliver description and is marked deferred for paid.

## Concepts
- deferred tool loading
- tool_search
- tool_call bridge
- prompt_builder.py
- Hermes agent

## Files
- `/home/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 3 · Confidence: 1_
