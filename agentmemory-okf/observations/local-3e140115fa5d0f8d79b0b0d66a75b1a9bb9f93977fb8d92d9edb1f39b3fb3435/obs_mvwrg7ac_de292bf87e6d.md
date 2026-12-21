---
type: CommandRun
title: Verify Hermes desktop app processes and GUI session on macOS
description: Inspected running Hermes processes, /dev/console session, and symlinked app path
resource: agentmemory://observation/obs_mvwrg7ac_de292bf87e6d
tags: ["Hermes desktop app", "macOS GUI session", "Electron/Chromium helper processes", "symlinked application bundle", "pgrep process listing", "commandrun"]
timestamp: 2026-10-31T18:54:45.729257+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

A diagnostic command checked whether the Hermes macOS desktop app is running and how it is installed. The results confirm the app is active with multiple Electron/Chromium helper processes and that /Applications/Hermes.app points to a release build under the user's hermes-agent directory.

## Facts
- Hermes desktop app runs from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app, PID 53699 (arm64).
- Additional child processes found: GPU helper (53703), network utility (53704), and renderer (53816) with --app-path pointing to app.asar under the same release folder.
- /dev/console owned by davec:staff, timestamped Oct 30 17:52; who lists davec logged in on console, ttys001 (Oct 30 15:50), and ttys004 (Oct 31 12:24).
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app, created Jul 4 05:52, owned by davec:admin.
- Command executed via hermes_tools terminal with pgrep -fl 'MacOS/[H]ermes' plus ls/who diagnostics; exit_code 0, duration 0.11s.

## Concepts
- Hermes desktop app
- macOS GUI session
- Electron/Chromium helper processes
- symlinked application bundle
- pgrep process listing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Applications/Hermes.app`

_Importance: 4 · Confidence: 1_
