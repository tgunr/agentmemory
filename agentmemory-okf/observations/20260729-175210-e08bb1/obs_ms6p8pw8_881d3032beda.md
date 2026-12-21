---
type: CommandRun
title: Read ComposerModelSource type from session.ts
description: Inspected lines 33-36 of hermes-agent desktop session store
resource: agentmemory://observation/obs_ms6p8pw8_881d3032beda
tags: ["TypeScript type definition", "session persistence", "commandrun"]
timestamp: 2026-07-29T23:11:49.780039+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 3
confidence: 1
---
# Summary

Ran sed to print lines 33-36 of session.ts, revealing the ComposerModelSource union type and a comment about persisting the last chat for relaunch continuity.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/store/session.ts
- Type ComposerModelSource = 'default' | 'manual' | (definition continues beyond line 36)
- Comment indicates restoring the last open chat on relaunch

## Concepts
- TypeScript type definition
- session persistence

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
