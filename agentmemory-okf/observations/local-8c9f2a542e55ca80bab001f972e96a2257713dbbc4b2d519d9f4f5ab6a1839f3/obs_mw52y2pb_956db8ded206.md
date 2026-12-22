---
type: CommandRun
title: Backblaze installation and process check
description: macOS diagnostic on host Mini.local for Backblaze app, processes, and library state
resource: agentmemory://observation/obs_mw52y2pb_956db8ded206
tags: ["macOS", "Backblaze", "bztransmit", "bzbmenu", "process inspection", "filesystem check", "commandrun"]
timestamp: 2026-11-06T14:38:44.779891+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic checked for Backblaze presence and activity on a macOS machine. The only output was the hostname and a state separator, with no app, process, or /Library/Backblaze matches observed. This helps rule out Backblaze as an active backup agent in the inspected environment.

## Facts
- hostname returned Mini.local
- ls -d /Applications/Backblaze.app produced no output, so no Backblaze app path was reported
- pgrep -fl "Backblaze|bztransmit|bzbmenu" produced no matching process lines
- ls -la /Library/Backblaze* produced no output, so no /Library/Backblaze entries were listed
- command exit code was 0

## Concepts
- macOS
- Backblaze
- bztransmit
- bzbmenu
- process inspection
- filesystem check

## Files
- `/Applications/Backblaze.app`

_Importance: 2 · Confidence: 1_
