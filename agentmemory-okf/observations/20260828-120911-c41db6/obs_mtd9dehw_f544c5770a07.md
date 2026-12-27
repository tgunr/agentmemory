---
type: Observation
title: Hermes vision capture shows session resume failure
description: Computer-use capture of the Hermes desktop app returned a screenshot with no interactable elements detected.
resource: agentmemory://observation/obs_mtd9dehw_f544c5770a07
tags: ["computer use", "vision capture", "desktop app inspection", "session resume failure", "UI sidebar", "code diff review", "observation"]
timestamp: 2026-08-28T18:01:40.001199+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A computer-use vision capture of the Hermes desktop app returned a 1568x1225 screenshot with zero detected interactable elements. The screen displays a Resume failed session not found banner alongside sidebar navigation and a discussion of gateway-switching UI and a code diff. This suggests a broken session resume or session lookup rather than a clean app state.

## Facts
- Capture used mode=vision for app Hermes with window title Hermes at 1568x1225.
- Tool reported 0 interactable elements and saved the screenshot to /Users/davec/.hermes/cache/images/computer_use_2a1a79fc720a4644864dee062ba1faf9.png.
- Vision analysis identified a prominent error banner reading Resume failed with subtext session not found.
- The sidebar shows SESSIONS, BOTS, FILES, and TERMINAL tabs, with active session Show gateway switching on mini.local. under Default and Ai categories.
- Main content discusses a bordered-chip class and testing gateway switching, includes a cp rollback command and /Applications/Hermes.app/Contents/Resources/app.asar, and shows 1 file changed for index.tsx with +10 -4 and a Review button.

## Concepts
- computer use
- vision capture
- desktop app inspection
- session resume failure
- UI sidebar
- code diff review

## Files
- `/Users/davec/.hermes/cache/images/computer_use_2a1a79fc720a4644864dee062ba1faf9.png`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
