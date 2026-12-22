---
type: CommandRun
title: Discovered helper commands in reminders-kanban plugin
description: Searched Python and Swift source for helper.run and op/case patterns
resource: agentmemory://observation/obs_mxu4g3ly_61df4ad67ce0
tags: ["helper.run command pattern", "Swift op == case matching", "reminders-kanban plugin", "commandrun"]
timestamp: 2026-12-19T07:54:42.118275+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

A terminal command extracted helper command identifiers from the reminders-kanban plugin's Python and Swift source files. The found commands—lists, read, read_many, test-lists—represent the available helper operations supported by the plugin. This matters for understanding the plugin's command surface and any dispatch logic that maps names to actions.

## Facts
- Command ran in /home/davec/.hermes/plugins/reminders-kanban
- Searched *.py files for helper.run("...") and native/reminders-helper/main.swift for op == "..." or case "..."
- Extracted unique command names: lists read read_many test-lists
- Exit code 0, no error, duration 219 ms

## Concepts
- helper.run command pattern
- Swift op == case matching
- reminders-kanban plugin

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban`
- `/home/davec/.hermes/plugins/reminders-kanban/native/reminders-helper/main.swift`

_Importance: 3 · Confidence: 1_
