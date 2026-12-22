---
type: CommandRun
title: Grep self._log calls in brain/loop.py
description: Enumerated structured logging event types in the agent loop
resource: agentmemory://observation/obs_mxxavn3m_8db7f1cc85e3
tags: ["structured logging", "agent event loop", "Python logging", "commandrun"]
timestamp: 2026-12-21T13:18:03.442295+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command grepped all self._log( invocations in freefall's brain/loop.py to inventory the structured logging events used by the agent loop. The results show heavy instrumentation covering command handling (refocus, refused types), stream processing, errors, retries, done checks, and timing, indicating loop.py is a central observability point for the agent's execution.

## Facts
- Command ran in /Users/davec/Work/freefall searching src/freefall/brain/loop.py for self._log( calls
- Found 40+ log call sites across lines 558 through 2581
- Event types include interrupt_ignored, refocus, decision_error, type_too_long, private_refused, background_refused, guide_refused, draw_refused, stroke_limit
- Additional types: stop_skipped, repeat_skipped, fast_path_fallback, frames_held, after_done, after_rejected, rejected, stream_diverged, stream_gap
- Additional types: reply_cut, provider_error, replan_skipped, done_check, early_done, turn_retry, asked, timing
- Command exit code 0, status ok, duration 130ms

## Concepts
- structured logging
- agent event loop
- Python logging

## Files
- `/Users/davec/Work/freefall/src/freefall/brain/loop.py`

_Importance: 4 · Confidence: 1_
