---
type: CommandRun
title: List macOS Notes folders via osascript
description: Queried default account folder names using AppleScript
resource: agentmemory://observation/obs_mtkanxph_ace5f0d4c86e
tags: ["macOS automation", "AppleScript", "osascript", "Notes app folders", "commandrun"]
timestamp: 2026-09-02T16:12:14.306160+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A terminal command used AppleScript (osascript) to ask the macOS Notes application for every folder name in the default account. The command succeeded and returned a comma-separated list of folder names, revealing how the user organizes notes across topics like programming, hardware, medical, legal, and personal projects.

## Facts
- Command: osascript -e 'tell application "Notes" to get name of every folder of default account'
- Exit code: 0, no error
- Returned 70+ folder names including AI, API Keys, Code, Hardware, Passwords, Projects, Software, Swift, Systems, ZFS Boot

## Concepts
- macOS automation
- AppleScript
- osascript
- Notes app folders

_Importance: 4 · Confidence: 1_
