---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list Gmail envelopes with date filter
resource: agentmemory://observation/obs_mxnp6us2_ed8808b4cbec
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T20:00:59.474801+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The attempt to filter himalaya envelope listings by a date using an 'after' argument failed because the argument is invalid for the 'list' command. The tool output suggests checking '--help' for correct syntax.

## Facts
- Command executed: himalaya envelope list --account gmail after 2026-12-11 limit 60 2&>1 | head -80
- Error: unexpected argument 'after' found
- The 'himalaya' CLI does not recognize the 'after' argument in the current context

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
