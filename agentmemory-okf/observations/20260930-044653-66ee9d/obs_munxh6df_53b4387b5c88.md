---
type: CommandRun
title: Investigated /compress manual compression semantics
description: Ran grep searches in Hermes agent context compressor and CLI info files
resource: agentmemory://observation/obs_munxh6df_53b4387b5c88
tags: ["context compression", "manual compression", "CLI info display", "token counts", "Hermes agent context compressor", "commandrun"]
timestamp: 2026-09-30T09:53:50.976743+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 2
confidence: 1
---
# Summary

The agent searched for manual compression entry points to confirm /compress "here [N]" semantics. The direct context_compressor.py grep found no matches, while cli_info_mixin.py exposes context-compressor token-count access. This clarified available CLI/context metadata but did not locate a manual compress handler in the searched file.

## Facts
- The search in /Users/davec/.hermes/hermes-agent/agent/context_compressor.py for manual_compress, compress_now, def run_manual, reason='manual', or 'manual' returned empty output with exit code 0.
- The search in /Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py returned compress references at lines 98-99 and 719-721.
- Lines 98-99 check for an agent and context_compressor attribute and read context_length from the agent's context compressor.
- Lines 719-721 set compressor to agent.context_compressor, compute last_prompt from compressor.last_prompt_tokens when positive otherwise 0, and set ctx_len from compressor.context_length.
- Both terminal commands completed successfully with exit code 0.

## Concepts
- context compression
- manual compression
- CLI info display
- token counts
- Hermes agent context compressor

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 2 · Confidence: 1_
