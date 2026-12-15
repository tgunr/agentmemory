---
type: CommandRun
title: Terminal command failure: screencapture
description: Attempted to capture a screenshot of the desktop
resource: agentmemory://observation/obs_mxnm7vx9_35bfb548d0f6
tags: ["screencapture", "display access error", "macOS command line", "commandrun"]
timestamp: 2026-12-14T18:37:48.765571+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

The attempt to take a screenshot using the screencapture utility failed because the system could not access or create an image from the current display. This prevents visual verification of the desktop state.

## Facts
- Command executed: screencapture -x /tmp/hermes-desktop-shot.png
- Error message: "could not create image from display"
- Exit code: 1

## Concepts
- screencapture
- display access error
- macOS command line

## Files
- `/tmp/hermes-desktop-shot.png`

_Importance: 3 · Confidence: 1_
