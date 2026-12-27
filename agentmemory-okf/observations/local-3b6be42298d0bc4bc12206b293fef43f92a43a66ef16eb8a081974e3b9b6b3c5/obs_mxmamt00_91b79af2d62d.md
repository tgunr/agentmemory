---
type: CommandRun
title: Start desktop app pack build in background
description: npm run pack in apps/desktop with CSC_IDENTITY_AUTO_DISCOVERY=false
resource: agentmemory://observation/obs_mxmamt00_91b79af2d62d
tags: ["npm pack", "desktop build", "electron-builder", "commandrun"]
timestamp: 2026-12-13T20:25:43.248637+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A background build was launched to pack the desktop app using npm run pack, with code-signing auto-discovery disabled. The process started successfully and will notify on completion.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Command: CSC_IDENTITY_AUTO_DISCOVERY=false npm run pack (piped tail -25)
- Background process started successfully, session_id proc_b662597c521c, pid 64455
- Timeout set to 900s; notify_on_complete enabled
- Start timestamp written to /tmp/desktop-build-start

## Concepts
- npm pack
- desktop build
- electron-builder

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
