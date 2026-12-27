---
type: CommandRun
title: Viewed helper.py build logic lines 140-240
description: reminders-kanban plugin helper build and app lifecycle code
resource: agentmemory://observation/obs_mxu57vwe_64759c3bdaf8
tags: ["helper build process", "code signing", "subprocess build.sh", "context manager", "pgrep process check", "commandrun"]
timestamp: 2026-12-19T08:16:18.494204+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Read lines 140-240 of helper.py showing the Reminders helper build process, including error handling for signing and toolchain failures, temporary directory builds, marker file validation, and the running-app context manager for concurrent access. The code also defines still_running() which checks for lingering helper processes via pgrep. This matters because it reveals how the plugin rebuilds, signs, and manages the helper application lifecycle on macOS.

## Facts
- Command: sed -n '140,240p' reminders_kanban/reminders/helper.py in /home/davec/.hermes/plugins/reminders-kanban
- Build failures with exit code 78 map to signing_required, exit code 79 maps to toolchain_required
- Build script is HELPER_SOURCE/build.sh, run with env vars RK_COMPILE_ONLY=0, RK_SIGNING_IDENTITY, RK_MACOS_TARGET default 14.0, 180s timeout
- Built apps are marked with a .rk-build file in the build directory; missing or symlinked marker causes rebuild
- _running_app context manager shares signed build across concurrent requests using shared lock
- still_running() uses pgrep -f on APP_NAME to detect helpers that never answered

## Concepts
- helper build process
- code signing
- subprocess build.sh
- context manager
- pgrep process check

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper.py`

_Importance: 5 · Confidence: 1_
