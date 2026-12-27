---
type: FileRead
title: Read useSubmission.ts submission/queue logic (lines 290-389)
description: TUI message submission hook: shell exec, queue editing, busy input routing, double-tap interrupt
resource: agentmemory://observation/obs_mufd8r0c_678bf4a1cbea
tags: ["React useCallback hook", "message queue management", "busy input routing", "terminal UI (TUI) composer", "interrupt/steer turn control", "fileread"]
timestamp: 2026-09-24T10:05:16.088898+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

Read the middle-to-late section of useSubmission.ts covering the submit orchestration. It handles shell commands, session-less enqueueing, queue item editing with busy-mode routing (interrupt/steer/queue), normal submission with interpolation, and empty double-tap interrupt/dequeue behavior. This is the core input-to-turn dispatch logic for the TUI composer.

## Facts
- File: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/useSubmission.ts (442 lines total)
- Lines 291-295: input starting with '!' triggers shellExec after clearing composer input
- Lines 297-305: when no live.sid, pushes to history, enqueues full text, clears input, returns
- Lines 307-330: queue edit flow uses composerRefs.queueEditRef; takeQueue picks item; busy mode routes to prependQueue (queue mode) or handleBusyInput (interrupt/steer) or sendQueued
- Lines 332-346: normal path pushes history; if busy calls handleBusyInput(queueItem(full)); else interpolates if shouldInterpolateSubmission then sends via prepareSubmission
- Lines 362-389: submit callback handles completions via completionToApplyOnSubmit; empty double-tap (DOUBLE_ENTER_MS) interrupts turn when busy with queued messages (keepBusy) or dequeues next when queue non-empty
- Key refs/state: composerActions, composerRefs, getUiState/patchUiState, turnController, handleBusyInput, interpolate, send, sendQueued, shellExec

## Concepts
- React useCallback hook
- message queue management
- busy input routing
- terminal UI (TUI) composer
- interrupt/steer turn control

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/useSubmission.ts`

_Importance: 6 · Confidence: 1_
