---
type: FileRead
title: Read Finder Automation Reference
description: Retrieving macOS integration patterns from documentation
resource: agentmemory://observation/obs_mxosea00_cade2fdde914
tags: ["macOS automation", "AppleScript", "BetterTouchTool", "SFSpeechRecognizer", "Swift CLI", "Automator Quick Actions", "fileread"]
timestamp: 2026-12-15T14:18:30.816609+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The user retrieved technical documentation regarding macOS Finder automation. The document outlines why Automator workflows should be avoided in favor of standalone AppleScripts invoked via BetterTouchTool or shell scripts, providing specific implementation patterns and pitfalls.

## Facts
- Automator Quick Actions are unreliable because AppleScript actions often fail to execute silently.
- Recommended architecture: Standalone AppleScript (.scpt) + BetterTouchTool (BTT) hotkeys + Swift speech recognizer.
- BTT URL schemes fail silently on duplicate triggers; use `get_triggers` to check for conflicts before adding.
- F1–F19 keys require the Fn modifier flag (8388608) in BTT configurations.
- Swift-based voice automation should use `SFSpeechRecognizer` with `requiresOnDeviceRecognition = true`.

## Concepts
- macOS automation
- AppleScript
- BetterTouchTool
- SFSpeechRecognizer
- Swift CLI
- Automator Quick Actions

## Files
- `references/finder-automation.md`

_Importance: 5 · Confidence: 1_
