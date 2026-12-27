---
type: CommandRun
title: Read reminders helper Python source via terminal
description: First 140 lines of helper.py in reminders-kanban plugin
resource: agentmemory://observation/obs_mxu4clbn_bbb0c38a0ab1
tags: ["macOS LaunchServices", "codesign verification", "fcntl file locking", "commandrun"]
timestamp: 2026-12-19T07:51:58.451325+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

The agent read the first 140 lines of the reminders helper module to understand how the plugin communicates with the native macOS Reminders app. The code handles code signing verification, build caching with file locking, and helper app lifecycle management through LaunchServices.

## Facts
- Executed: cd /home/davec/.hermes/plugins/reminders-kanban && sed -n '1,140p' reminders_kanban/reminders/helper.py
- Tool: terminal, status: ok, duration: 137ms
- File implements native macOS Reminders helper app integration via LaunchServices
- HELPER_SOURCE resolves to native/reminders-helper relative to the plugin
- Uses codesign --verify --deep --strict and codesign -dvv for signature verification
- HelperError class carries code, message, current, and request attributes
- _lock uses fcntl.flock with LOCK_SH or LOCK_EX on cache.lock in BUILD_DIR
- KEEP_UNUSED_FOR is 14 days; _used marks builds with .rk-build marker at most once per hour

## Concepts
- macOS LaunchServices
- codesign verification
- fcntl file locking

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper.py`

_Importance: 4 · Confidence: 1_
