---
type: discovery
title: Discovered process_manage tool interface via tool_describe
description: Post-tool-call hook output describing terminal process management capabilities
resource: agentmemory://observation/obs_mxhr9o61_f6d6ca71fe3f
tags: ["process_manage tool", "terminal process management", "subagent process handoff", "gestión de procesos de terminal", "discovery"]
timestamp: 2026-12-10T16:12:33.049721+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The agent called tool_describe to introspect the process_manage tool, receiving its full schema. This reveals how to poll, wait on, write to, kill, and handoff background terminal processes, including subagent process transfer semantics and 7-day result retention limits.

## Facts
- Tool: tool_describe with input names=["process_manage"], duration 1210ms, status ok, no error
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- session_id required except for 'list'; accepts unique prefix (e.g., '4dae' for proc_4dae56ca81f6)
- write sends raw bytes without newline; submit appends Enter for answering prompts
- close sends EOF to stdin; kill terminates the process
- handoff (subagents only) transfers a running process to parent agent with a one-sentence purpose in data field
- Completed results remain retrievable by session_id for up to 7 days, newest 64 results per profile with rolling output tail
- wait blocks until exit or timeout (min 1 second); poll returns status + new output; log returns full paged output
- acknowledge boolean skips notify_on_complete turn for polled exited processes

## Concepts
- process_manage tool
- terminal process management
- subagent process handoff
- gestión de procesos de terminal

## Files
- `tool_describe`

_Importance: 5 · Confidence: 1_
