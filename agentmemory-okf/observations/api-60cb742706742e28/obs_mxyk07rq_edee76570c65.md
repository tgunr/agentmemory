---
type: CommandRun
title: Verified PopClip Ask Hermes Config.plist via SSH
description: Remote lint and defaults lookup on mini.local
resource: agentmemory://observation/obs_mxyk07rq_edee76570c65
tags: ["plutil lint", "macOS defaults", "PopClip extension configuration", "SSH BatchMode remote command", "commandrun"]
timestamp: 2026-12-22T10:21:19.574555+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A remote diagnostic checked the PopClip Ask Hermes extension's Config.plist syntax and looked for Hermes-related PopClip defaults. The plist lint passed successfully; no additional Hermes settings appeared in the captured output.

## Facts
- Executed an SSH command to davec@mini.local with BatchMode enabled and a timeout of 8 seconds.
- plutil -lint reported /Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist: OK.
- The command also ran defaults read com.pilotmoon.popclip and piped it through grep for hermes with context lines and head -40, but the captured output contained only the plutil OK line.

## Concepts
- plutil lint
- macOS defaults
- PopClip extension configuration
- SSH BatchMode remote command

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`

_Importance: 3 · Confidence: 1_
