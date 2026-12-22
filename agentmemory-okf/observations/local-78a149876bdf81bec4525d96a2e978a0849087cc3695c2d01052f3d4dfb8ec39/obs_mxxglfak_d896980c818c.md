---
type: FileRead
title: StreamGuard deduplicates streamed LLM deltas
description: Reading stream_guard.py to understand how duplicate/reordered/reconnected stream chunks are filtered before command execution
resource: agentmemory://observation/obs_mxxglfak_d896980c818c
tags: ["stream deduplication", "LLM streaming deltas", "offset/attempt tracking", "divergence detection", "command execution guard", "fileread"]
timestamp: 2026-12-21T15:58:04.460658+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The read exposed the StreamGuard class that wraps provider delta streams so the brain's parser sees each reply line exactly once, preventing double execution of commands like "click 10 20" when transports resend or reorder chunks or a retried turn starts over. The design handles deduplication, gap filling, attempt restarts, and divergence detection, which matters because running half of two divergent plans would corrupt automation state.

## Facts
- File defines StreamGuard in src/freefall/brain/stream_guard.py with MAX_PENDING = 256; waiting more than that means the stream is broken.
- StreamGuard state: text (what was passed on), attempt (current attempt index), _got (this attempt's contiguous text from offset 0), _pending dict of offset -> text awaiting a gap, repeats (dropped duplicates), reordered (chunks waiting), restarts (attempts after first), diverged (reason stream cannot be trusted).
- feed(chunk) returns new text to pass on ("" if chunk adds nothing): non-Delta plain str passes through unchanged since it carries no position and the model may intentionally repeat a line; Delta chunks have offset and attempt and are deduplicated.
- Chunks with attempt less than current attempt are dropped as repeats from a replaced attempt; a higher attempt resets _got and _pending, increments restarts, and only passes text beyond what already ran after verifying it starts with that text.
- Chunks fully within already-received text are dropped when text matches; conflicting text at the same offset calls _stop (stream not trustworthy). A chunk ahead of a gap is stored in _pending and waits; arriving chunks are emitted in order via _emit.
- Divergence (new attempt whose text disagrees with lines already run) sets self.diverged and stops the turn so the planner re-screens the screen rather than running half of two plans.
- missing property returns len(self._pending), i.e., chunks still waiting for an unfilled gap.

## Concepts
- stream deduplication
- LLM streaming deltas
- offset/attempt tracking
- divergence detection
- command execution guard

## Files
- `/Users/davec/Work/freefall/src/freefall/brain/stream_guard.py`

_Importance: 5 · Confidence: 1_
