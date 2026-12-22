---
type: FileRead
title: Read brain loop command dispatch and gate assessment logic
description: Inspected lines 1355 onward of freefall/brain/loop.py during a post-tool-call observation
resource: agentmemory://observation/obs_mxxgjlvh_4fe377e364ef
tags: ["brain loop command dispatch", "async gate assessment", "mouse hold safety", "draw budget release", "task-scoped notes", "fileread"]
timestamp: 2026-12-21T15:56:39.677553+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A read of loop.py shows how the brain loop dispatches commands and consults an async gate for assessment before execution. Mouse holds without a prior known point are denied to allow safe release, and denied draw commands release draw budget. This clarifies command authorization, note binding, and timing metadata in the loop.

## Facts
- Read offset 1355 with limit 60 from /Users/davec/Work/freefall/src/freefall/brain/loop.py; the output was truncated after the denial path began.
- Command dispatch handles verb point by cancelling any existing assessment and calling _point, verb inspect by calling _inspect, verb task by calling _task_cmd, say and answer/el_answer by appending text to said, and done by setting _done_summary.
- For note commands, note_task_id is reused if already set, otherwise the active task id is used so notes remain bound to the task at dispatch even if the active task changes while waiting for the client to accept the command.
- If no assessment exists, context is built from Task: self.task and Recent: joined confirmed[-4:], then _plan supplies keyword arguments for asyncio.ensure_future(self.gate.assess(cmd, frame, context, **plan)).
- A mouse hold with no known hold point cancels the assessment and is denied with a message requiring the pointer to be moved to the start point first, such as move X Y, before holding mouse; the refusal is appended to feedback.
- Timing metadata records the verdict, risk_backend for fast verdicts, and when risk is set records rounded risk, decision_ms, and risk_backend; denied draw verbs release the draw budget.

## Concepts
- brain loop command dispatch
- async gate assessment
- mouse hold safety
- draw budget release
- task-scoped notes

## Files
- `/Users/davec/Work/freefall/src/freefall/brain/loop.py`

_Importance: 4 · Confidence: 1_
