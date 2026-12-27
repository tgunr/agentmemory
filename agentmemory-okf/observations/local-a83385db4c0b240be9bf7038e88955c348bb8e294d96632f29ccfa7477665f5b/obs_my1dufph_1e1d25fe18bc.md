---
type: Error
title: Incorrect tool invocation: terminal called via tool_call wrapper
description: Attempted to read nightly.log tail via deferred tool wrapper
resource: agentmemory://observation/obs_my1dufph_1e1d25fe18bc
tags: ["tool invocation error", "deferred vs direct tool calls", "error"]
timestamp: 2026-12-24T09:52:10.757259+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 2
confidence: 1
---
# Summary

The agent attempted to invoke the terminal tool through the deferred tool_call wrapper, which failed because terminal is directly available. The intended command was to read the last 15 lines of nightly.log at /Users/davec/data/consolidated-okf/nightly.log. The call must be retried by invoking terminal directly.

## Facts
- Tool "terminal" is directly-listed, not deferred, so it must be called directly rather than through tool_call
- Command attempted: tail -n 15 /Users/davec/data/consolidated-okf/nightly.log
- Duration: 2527ms before error returned
- Error message: 'terminal' is a directly-listed tool, not a deferred one. Call it directly instead of via tool_call.

## Concepts
- tool invocation error
- deferred vs direct tool calls

## Files
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 2 · Confidence: 1_
