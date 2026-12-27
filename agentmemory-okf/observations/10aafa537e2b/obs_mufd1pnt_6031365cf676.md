---
type: FileRead
title: Read useSubmission.ts shell/busy input logic
description: Lines 120-219 of 442 in Hermes TUI submission hook
resource: agentmemory://observation/obs_mufd1pnt_6031365cf676
tags: ["React useCallback hooks", "Shell command execution via RPC", "Busy input handling (queue/steer/interrupt)", "Text interpolation with shell commands", "fileread"]
timestamp: 2026-09-24T09:59:47.735491+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the middle section of useSubmission.ts, revealing how the Hermes TUI handles shell command execution, text interpolation with shell output, and busy-input routing. This is core submission logic for the agent UI, showing command execution via gw.request RPC and three busy-input modes (queue/steer/interrupt) honoring config.yaml.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/useSubmission.ts
- Total lines: 442; file size: 14197 bytes; read was truncated at line 219
- shellExec (line 130) sends `!cmd` via gw.request('shell.exec', ...), streams stdout/stderr via sys(), handles errors and exit codes
- interpolate (line 159) regex-matches ${...} patterns, executes each via shell.exec, splices results back into text
- sendQueued (line 180) routes: '!' prefix to shellExec, interpolated text to interpolate(send), otherwise sends directly
- handleBusyInput (line 208) implements busy_input_mode from config.yaml: queue (legacy), steer (inject into current turn), interrupt (default, immediate submit)
- Read hint: use offset=220 to continue reading the file

## Concepts
- React useCallback hooks
- Shell command execution via RPC
- Busy input handling (queue/steer/interrupt)
- Text interpolation with shell commands

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/useSubmission.ts`

_Importance: 4 · Confidence: 1_
