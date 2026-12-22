---
type: FileRead
title: Read live agent draw and check tool implementations
description: agent.py lines 700+ show drawing and screen-check behavior
resource: agentmemory://observation/obs_mxxgii5h_5c8b0b5abd43
tags: ["live agent tools", "tool_draw", "tool_check", "screen reference resolution", "drawing commands", "asyncio timeout", "act_lock", "denials", "fileread"]
timestamp: 2026-12-21T15:55:48.197356+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The agent read a slice of the live agent implementation covering act result handling and two tools, tool_draw and tool_check. These details show how drawing commands are reference-resolved, validated, locked, denied-tracked, and verified against fresh screen frames.

## Facts
- read_file on /Users/davec/Work/freefall/src/freefall/live/agent.py with offset 700 and limit 90 returned status ok; output was truncated after line 756.
- The shown execution loop calls self.s.live_act([resolved]), appends the last output status to done, updates self.last_act_t, and returns ok False with done and error when act_failed(status); denied statuses increment self.denials.
- tool_draw is documented to draw lines only through the same path as act, respecting the brain draw limits and client checks, with @target becoming its centre.
- tool_draw accepts lines as list[str] or str, splits strings into non-empty lines, rejects empty input with ok False and error 'no lines', and processes at most the first 12 lines.
- tool_draw resolves screen references using REF: descriptions via self.resolver.find and ids via self.refs, replacing them with x y coordinates; missing references return ok False with a could not find ... on screen error.
- Each line must parse via parse_line with frame width and height when available and produce a Command whose verb is in draw.ALL_DRAW_VERBS; otherwise tool_draw returns ok False with the line repr and reason or not a draw line.
- tool_draw runs under self.act_lock; if self.denials changed since capture it returns ok False with done [] and QUEUED_AFTER_DENY, then calls self.s.live_act(ready) and increments self.denials when any output is denied.
- tool_draw treats output as failed if any item starts with busy or contains denied, error, or not drawn, and returns ok not failed with done outputs.
- tool_check waits up to 1.2 s for a frame newer than last_act_t plus 0.15 when last_act_t is set, returns ok False with no screen frame if absent, then creates a predicate Question named check with the user question or default Is the task done?.
- tool_check calls self.decider.decide with the frame image inside asyncio.timeout(8), increments self.metrics.decisions, and starts from answers[0].probability; the displayed snippet ends mid-expression there.

## Concepts
- live agent tools
- tool_draw
- tool_check
- screen reference resolution
- drawing commands
- asyncio timeout
- act_lock
- denials
- screen ring frames

## Files
- `/Users/davec/Work/freefall/src/freefall/live/agent.py`

_Importance: 5 · Confidence: 1_
