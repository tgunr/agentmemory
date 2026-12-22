---
type: discovery
title: Reminders kanban helper architecture discovered
description: Python bridge calls native macOS Reminders helper app via subprocess
resource: agentmemory://observation/obs_mxu4cfnb_0fddecb7df32
tags: ["Python subprocess bridge to native macOS app", "reminders-kanban helper architecture", "LaunchServices helper invocation", "discovery"]
timestamp: 2026-12-19T07:51:51.095973+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 6
confidence: 1
---
# Summary

A grep search revealed that reminders-kanban bridges Python to a native macOS Reminders helper app. The helper.py module launches the native app via subprocess/codesign verification, while completion.py and edits.py delegate reminder operations to helper.run(). The native side is Swift source under native/reminders-helper with a build script.

## Facts
- reminders_kanban/reminders/helper.py imports subprocess and calls native/reminders-helper via LaunchServices
- HELPER_SOURCE path = Path(__file__).resolve().parents[2] / "native" / "reminders-helper"
- APP_NAME = "RK Reminders Helper.app", BUILD_DIR = ~/Library/Caches/reminders-kanban/helper
- completion.py and edits.py both call helper.run() and catch helper.HelperError
- native/reminders-helper contains Swift files: main.swift, Edit.swift, Read.swift, Delegation.swift, Build.sh, Info.plist
- Settings references found in chat_preview/__init__.py (REPLY prefix) and links/__init__.py (API prefix)

## Concepts
- Python subprocess bridge to native macOS app
- reminders-kanban helper architecture
- LaunchServices helper invocation

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/helper.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/completion.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/edits.py`
- `/home/davec/.hermes/plugins/reminders-kanban/native/reminders-helper/main.swift`

_Importance: 6 · Confidence: 1_
