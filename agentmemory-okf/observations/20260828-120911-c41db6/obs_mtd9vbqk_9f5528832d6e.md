---
type: Observation
title: Hermes vision capture shows resume failure
description: Computer-use vision capture of the Hermes desktop app
resource: agentmemory://observation/obs_mtd9vbqk_9f5528832d6e
tags: ["computer use vision capture", "Hermes desktop app", "session resume failure", "gateway selection UI", "file change diff", "rollback command", "observation"]
timestamp: 2026-08-28T18:15:36.232329+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A vision capture of the Hermes desktop app revealed a session-resume error and a UI state where gateway selection was still missing. The capture included sidebar navigation, file-change context, and a rollback command, making it useful for diagnosing the failed resume and gateway workflow.

## Facts
- Capture mode was vision, app Hermes, window title Hermes, dimensions 1456x1137.
- The screenshot reported 0 interactable elements and saved to /Users/davec/.hermes/cache/images/computer_use_3108a08340324db7b03d76f2aaef8bd7.png.
- A top-center error pop-up displayed "Resume failed" and "session not found".
- The desktop was in dark mode with a two-pane layout: sidebar left and main content right.
- The sidebar had tabs SESSIONS, BOTS, FILES, and TERMINAL; navigation included New session, Capabilities, Messaging, Artifacts, Scheduled jobs, and Kanban; a Search sessions field and sessions were listed, with "Show gateway switching on mini.local" highlighted.
- The main area contained technical UI verification instructions, a rollback command beginning with cp /Applications/Hermes.app/, and a file change summary showing 1 file changed in index.tsx with +10 -4 lines.
- The input bar contained "still no gateway selection" with microphone, mute, screen share, and send icons.

## Concepts
- computer use vision capture
- Hermes desktop app
- session resume failure
- gateway selection UI
- file change diff
- rollback command

## Files
- `/Users/davec/.hermes/cache/images/computer_use_3108a08340324db7b03d76f2aaef8bd7.png`

_Importance: 4 · Confidence: 1_
