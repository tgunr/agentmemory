---
type: CommandRun
title: Background TypeScript type-check launched for desktop app
description: Runs tsc -p . --noEmit in ~/.hermes/hermes-agent/apps/desktop and counts TS errors
resource: agentmemory://observation/obs_ms6plptq_6d0db86d4a00
tags: ["TypeScript type checking", "tsc --noEmit", "background process execution", "commandrun"]
timestamp: 2026-07-29T23:21:56.218419+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 2
confidence: 1
---
# Summary

A background TypeScript type-check was started to count compile errors in the desktop app project. The process launched successfully and will report the error count on completion via notification.

## Facts
- Command executed: cd ~/.hermes/hermes-agent/apps/desktop && npx tsc -p . --noEmit 2>&1 | grep "error TS" | wc -l
- TypeScript compiler run with noEmit, project build (tsc -p .), filtered to lines containing "error TS" and counted
- Launched as background process: session_id proc_0f898196ba46, pid 29633, notify_on_complete enabled
- Initial response only confirmed "Background process started" (exit_code 0); the error count has not yet been returned

## Concepts
- TypeScript type checking
- tsc --noEmit
- background process execution

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 2 · Confidence: 1_
