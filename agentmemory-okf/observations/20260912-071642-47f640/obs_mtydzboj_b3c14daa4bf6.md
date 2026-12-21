---
type: CommandRun
title: Search for active-session focus markers in Hermes agent
description: Diagnostic grep over Python/TypeScript/JavaScript source to locate session selection logic
resource: agentmemory://observation/obs_mtydzboj_b3c14daa4bf6
tags: ["session focus tracking", "codebase grep search", "Hermes agent", "commandrun"]
timestamp: 2026-09-12T12:53:50.945438+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A diagnostic grep was run to identify how the Hermes agent tracks focused or selected sessions. The results were saved to /tmp/ku_focus.txt for follow-up inspection, indicating the search succeeded and produced a small set of matching lines.

## Facts
- Command changed to ~/.hermes/hermes-agent and grepped for selectedSession, currentSessionId, focusedSession, focus_session, and set_current_session.
- Search included .py, .ts, .tsx, and .js files while excluding node_modules.
- Results were written to /tmp/ku_focus.txt and the file contained 26 lines.
- Command exited with code 0 and no error output.

## Concepts
- session focus tracking
- codebase grep search
- Hermes agent

## Files
- `/tmp/ku_focus.txt`

_Importance: 2 · Confidence: 1_
