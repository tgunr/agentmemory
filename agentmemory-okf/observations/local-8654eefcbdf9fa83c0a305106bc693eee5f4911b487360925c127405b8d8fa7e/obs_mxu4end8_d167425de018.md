---
type: CommandRun
title: Hermes plugin doctor validates reminders-kanban
description: Terminal diagnostic for plugin at /home/davec/.hermes/plugins/reminders-kanban
resource: agentmemory://observation/obs_mxu4end8_d167425de018
tags: ["plugin doctor", "Hermes plugin", "health check", "reminders-kanban", "commandrun"]
timestamp: 2026-12-19T07:53:34.412112+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command ran the Hermes plugin doctor diagnostic on the reminders-kanban plugin located at /home/davec/.hermes/plugins/reminders-kanban. The plugin version 0.1.0-beta.8 passed all health checks including runtime discovery, manifest parsing, import, and registration, reporting 2 tools and 1 hook registered with exit code 0.

## Facts
- Command: cd /home/davec && hermes plugins doctor reminders-kanban 2>&1 | tail -15
- Plugin: reminders-kanban 0.1.0-beta.8 (standalone) at /home/davec/.hermes/plugins/reminders-kanban
- Status: OK - runtime discovery, manifest parsing, import, and registration passed
- Registrations: 2 tool(s), 1 hook(s)
- Exit code: 0, duration: 5116 ms
- Task ID: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e

## Concepts
- plugin doctor
- Hermes plugin
- health check
- reminders-kanban

## Files
- `/home/davec/.hermes/plugins/reminders-kanban`

_Importance: 5 · Confidence: 1_
