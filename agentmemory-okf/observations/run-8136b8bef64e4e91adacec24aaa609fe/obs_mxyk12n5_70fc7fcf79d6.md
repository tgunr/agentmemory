---
type: CommandRun
title: Inspected PopClip Extensions on mini.local via SSH
description: Remote diagnostic listing of PopClip extension bundles on davec@mini.local
resource: agentmemory://observation/obs_mxyk12n5_70fc7fcf79d6
tags: ["PopClip extensions", "macOS Application Support directory", "SSH remote inspection", "Config.plist extension configuration", "Hermes PopClip extension", "commandrun"]
timestamp: 2026-12-22T10:21:59.585968+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 3
confidence: 1
---
# Summary

A remote diagnostic inspected the PopClip extension folder on the Mac mini to check the Ask-Hermes extension and whether extensions were disabled. It confirmed six installed bundles and a Config.plist-only ask-hermes folder, with no Settings.plist in the app data dir.

## Facts
- Command ran over SSH to davec@mini.local with BatchMode=yes and timeout 15, executed via execute_code/hermes_tools terminal; exit code 0.
- $HOME/Library/Application Support/PopClip/Extensions contains 6 bundles: devonthink3, perplexity-app, devdocs, rtc, ask-hermes, notes, plus Extensions.plist (1199 bytes); ls | wc -l returned 7.
- @com.hermes.popclip.extension.ask-hermes.popclipext contains only Config.plist (1289 bytes, mode -rw-------, dated Jul 25 11:39) — no executable or bundle payload visible.
- PopClip app directory $HOME/Library/Application Support/PopClip/ holds _ActivityData (323020 bytes), _LaunchData (245 bytes), Data/ and Extensions/ dirs; no Settings.plist present.

## Concepts
- PopClip extensions
- macOS Application Support directory
- SSH remote inspection
- Config.plist extension configuration
- Hermes PopClip extension

## Files
- `$HOME/Library/Application Support/PopClip/Extensions`
- `$HOME/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`
- `$HOME/Library/Application Support/PopClip/Extensions/Extensions.plist`

_Importance: 3 · Confidence: 1_
