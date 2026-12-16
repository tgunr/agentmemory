---
type: Error
title: Tool Call Error: Invalid use of terminal tool
description: Attempted to call 'terminal' through the 'tool_call' wrapper
resource: agentmemory://observation/obs_mxmbd10k_2f43ba7fd6e5
tags: ["tool orchestration error", "direct tool invocation", "deferred tool call", "error"]
timestamp: 2026-12-13T20:46:06.692338+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 0.9
---
# Summary

The agent attempted to execute a complex shell command by nesting a 'terminal' call inside a 'tool_call' tool. This triggered an error because 'terminal' must be invoked directly rather than through the deferred tool-calling interface.

## Facts
- The 'terminal' tool is a directly-listed tool and cannot be called via the 'tool_call' deferred mechanism.
- The attempted command was a complex pipeline involving multiple directory listings for /Volumes/design/Etsy/4_longpanel/ and local cache paths.

## Concepts
- tool orchestration error
- direct tool invocation
- deferred tool call

## Files
- `/Volumes/design/Etsy/4_longpanel/`
- `/Volumes/design/Etsy/4_longpanel/concepts/`
- `/Users/davec/.hermes/cache/scratch/lp/`

_Importance: 5 · Confidence: 0.9_
