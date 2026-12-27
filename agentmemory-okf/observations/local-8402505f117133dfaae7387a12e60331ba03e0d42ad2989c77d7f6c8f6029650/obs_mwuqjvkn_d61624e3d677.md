---
type: CommandRun
title: Diagnosing failed observation compression via state store
description: Post-tool-call hook investigation found timed-out terminal observation
resource: agentmemory://observation/obs_mwuqjvkn_d61624e3d677
tags: ["state store", "observation compression", "post_tool_call hook", "command timeout", "commandrun"]
timestamp: 2026-11-24T13:33:47.543246+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A Python script was run to inspect raw observation files in the state store after a compression failure. It located obs_mwteth6y_4fcc8b2a4f98, a post_tool_call hook for the terminal tool whose output recorded a command timeout after 180 seconds (exit code 124), confirming the root cause of the failed compression. The diagnostic command itself completed successfully in 347ms.

## Facts
- Python script read binary observation files directly from state store at /Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin
- Found observation obs_mwteth6y_4fcc8b2a4f98 with compression status "failed"
- Failed observation was hookType post_tool_call, toolName terminal, output showed command timed out after 180s with exit_code 124
- Investigating command completed in 347ms with status ok, task_id local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
- Multiple other observations had hookType/toolName None with empty output

## Concepts
- state store
- observation compression
- post_tool_call hook
- command timeout

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3Alocal-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650.bin`

_Importance: 5 · Confidence: 1_
