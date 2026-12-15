---
type: CommandRun
title: Search for TERMINAL_CWD usage
description: grep for environment variable usage in Python files
resource: agentmemory://observation/obs_mxnsjuv4_7887661fc2fd
tags: ["environment variable", "working directory", "TERMINAL_CWD", "process environment", "commandrun"]
timestamp: 2026-12-14T21:35:04.960721+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The agent searched the codebase to understand how the TERMINAL_CWD environment variable is utilized. The results show it is frequently used in evaluation worker scripts to set the working directory and is documented within tool logic.

## Facts
- Searched for "TERMINAL_CWD" in .py files, excluding tests and specific os.environ access patterns.
- Found multiple occurrences in evals/ and tools/ directories.
- Usage patterns include setting os.environ["TERMINAL_CWD"] in worker/runner scripts and docstring references in tools.

## Concepts
- environment variable
- working directory
- TERMINAL_CWD
- process environment

## Files
- `/Users/davec/.hermes/hermes-agent/evals/prompt_footprint/property_guidance.py`
- `/Users/davec/.hermes/hermes-agent/evals/sibling_prompt_cache/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/readtool/runner.py`
- `/Users/davec/.hermes/hermes-agent/evals/process_result_receipt_probe.py`
- `/Users/davec/.hermes/hermes-agent/evals/prefix_rediet/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/tts_connections_deferral/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/schema_dedupe/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/worktree_prompt_prefix.py`
- `/Users/davec/.hermes/hermes-agent/evals/child_cache_marker/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/delegation_grouping/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/core_tool_deferral/worker.py`
- `/Users/davec/.hermes/hermes-agent/tools/mcp/transport.py`
- `/Users/davec/.hermes/hermes-agent/tools/code_execution_env.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 4 · Confidence: 1_
