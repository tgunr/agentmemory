---
type: CommandRun
title: Remote Hermes app and git state inspection
description: SSH to pro.local checked branch, MoveToProfileItems history, dist assets, Hermes.app, and profiles dir
resource: agentmemory://observation/obs_mvul9m56_eef08b9ca55d
tags: ["Hermes desktop app", "Electron app.asar", "git history search -S", "MoveToProfileItems", "session-actions-menu.tsx", "commandrun"]
timestamp: 2026-10-30T06:26:08.339350+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic SSH command on pro.local to inspect the Hermes desktop agent repository state. It confirmed the repo is on main, found no history touching "MoveToProfileItems" in session-actions-menu.tsx, verified built dist assets and the installed Hermes.app with app.asar, and found no profiles directory contents.

## Facts
- SSH target: pro.local, repo path: ~/.hermes/hermes-agent
- Current git branch: main
- git log -S "MoveToProfileItems" on apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx returned no commits
- Dist assets exist in ~/.hermes/hermes-agent/apps/desktop/dist/assets (KaTeX font files, dated Oct 29)
- /Applications/Hermes.app exists and contains Contents/Resources/app.asar (8,797,180 bytes)
- ls ~/.hermes/profiles returned no visible output

## Concepts
- Hermes desktop app
- Electron app.asar
- git history search -S
- MoveToProfileItems
- session-actions-menu.tsx

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `~/.hermes/hermes-agent/apps/desktop/dist/assets`
- `~/.hermes/profiles`

_Importance: 5 · Confidence: 1_
