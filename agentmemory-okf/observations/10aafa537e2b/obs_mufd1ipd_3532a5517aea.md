---
type: Search
title: Search for shell/bang command handling in TUI source
description: grep in ~/.hermes/hermes-agent/ui-tui/src for bang/shell command references
resource: agentmemory://observation/obs_mufd1ipd_3532a5517aea
tags: ["shell command dispatch", "TUI submission handling", "shell.exec gateway request", "search"]
timestamp: 2026-09-24T09:59:38.732675+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

The search located the TUI's shell command dispatch paths, primarily in useSubmission.ts and submissionCore.ts, plus related hotkey documentation and tests. These references are useful for tracing how ! commands and shell.exec requests are routed and validated.

## Facts
- Command searched ui-tui/src for bang, shell, !cmd, and exclamation references.
- ui-tui/src/app/useSubmission.ts contains shellExec and shell.exec request handling around lines 130-294.
- ui-tui/src/app/submissionCore.ts contains shell escape handling.
- ui-tui/src/content/hotkeys.ts documents !cmd shell execution and {!cmd} inline interpolation.
- Tests cover prompt shell handling and submissionCore behavior.

## Concepts
- shell command dispatch
- TUI submission handling
- shell.exec gateway request

## Files
- `ui-tui/src/app/useSubmission.ts`
- `ui-tui/src/app/submissionCore.ts`
- `ui-tui/src/content/hotkeys.ts`

_Importance: 4 · Confidence: 1_
