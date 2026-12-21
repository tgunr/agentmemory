---
type: CommandRun
title: Background npm build started for desktop app
description: Hermes desktop application build initiated in terminal
resource: agentmemory://observation/obs_ms6pbi0l_b1db89fb3972
tags: ["npm build", "background process", "desktop application build", "commandrun"]
timestamp: 2026-07-29T23:13:59.535649+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 5
confidence: 1
---
# Summary

A background build process was launched for the Hermes desktop application using npm run build. Because notify_on_complete=true was not specified, the process runs silently and the agent must manually poll or wait to determine the build outcome.

## Facts
- Directory: ~/.hermes/hermes-agent/apps/desktop
- Command: npm run build 2>&1 | tail -30
- Background process session ID: proc_a9e28684589b
- Process PID: 78289
- notify_on_complete was not set, so the build runs silently without exit notification

## Concepts
- npm build
- background process
- desktop application build

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
