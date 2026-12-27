---
type: CommandRun
title: Memory tool update failed due to missing action
description: post_tool_call hook attempted to replace memory text but action was 'None'
resource: agentmemory://observation/obs_muwfhffl_1840153a6242
tags: ["Hermes CLI", "quick-command args", "sqlite project database", "stale .pyc mtime", "memory tool error", "commandrun"]
timestamp: 2026-10-06T08:40:05.213414+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook invoked the memory tool to update quick-command documentation, but the action field was 'None' instead of add/replace/remove, causing the update to fail. The text being replaced contains Hermes CLI build hashes, restart requirements from stale .pyc files, /apply optimization usage, and sqlite project DB rename instructions.

## Facts
- Memory tool error: Unknown action 'None'. Use: add, replace, remove; success: false
- Quick-command args module: hermes_cli/quick_command_args.py (pve build 758dfae1fb, pro e175cc4056)
- CODE patch requires restart; stale .pyc mtime proves it
- Detail AM 201; /apply = optimize.py --apply-last
- Hermes desktop projects stored in ~/.hermes/projects.db (sqlite); desktop_project tool has no rename — edit name+slug in DB, verify with list

## Concepts
- Hermes CLI
- quick-command args
- sqlite project database
- stale .pyc mtime
- memory tool error

## Files
- `hermes_cli/quick_command_args.py`
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
