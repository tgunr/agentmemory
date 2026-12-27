---
type: CommandRun
title: Hermes process tree and launchd services inspection
description: Terminal command probing parent PIDs and launchd job targets for Hermes agent
resource: agentmemory://observation/obs_mt5il1r8_fdd9f1f2cfb8
tags: ["process tree inspection", "launchd services", "Hermes agent architecture", "ui-tui", "commandrun"]
timestamp: 2026-08-23T07:57:23.873468+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Investigated the Hermes process hierarchy and launchd service registration to understand how the UI-TUI node process relates to the main hermes agent and which background jobs are managed by launchd. The ui-tui process (22247) is a child of the main hermes process (22207), and several hermes-related launchd jobs are active in the user gui domain.

## Facts
- PID 54544 (zsh) has parent PPID 54435
- PID 22247 runs node ui-tui entry at /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js with parent PID 22207
- Launchd jobs include ai.hermes.webui-watchdog, ai.hermes.webui (PID 1292), com.davec.hermes.gitautocommit, and ai.hermes.gateway (PID 62598, PPID 143)
- gui domain print confirms ai.hermes.webui-watchdog, com.davec.hermes.gitautocommit, ai.hermes.webui, ai.hermes.gateway as launchd targets

## Concepts
- process tree inspection
- launchd services
- Hermes agent architecture
- ui-tui

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/node/bin/node`

_Importance: 5 · Confidence: 1_
