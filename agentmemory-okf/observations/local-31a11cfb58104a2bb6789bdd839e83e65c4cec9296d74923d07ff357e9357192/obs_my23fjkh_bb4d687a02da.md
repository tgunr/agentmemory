---
type: CommandRun
title: computer_use screen capture of Music app returned empty
description: post_tool_call hook observation
resource: agentmemory://observation/obs_my23fjkh_bb4d687a02da
tags: ["computer_use", "screen capture", "SOM UI automation", "commandrun"]
timestamp: 2026-12-24T21:48:25.937861+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 2
confidence: 1
---
# Summary

A computer_use tool call captured the screen of the Music application using SOM mode but returned an empty result with zero dimensions and no interactable elements, despite completing successfully in 2782ms.

## Facts
- Tool: computer_use, action: capture, app: Music, mode: som, PID: 34799, window ID: 33138
- Result: 0x0 dimensions, empty window title, 0 interactable elements
- Status: ok, duration: 2782ms, no error
- Task ID: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
- Tool call ID: call_d32cf8fbb50a667e69d67071

## Concepts
- computer_use
- screen capture
- SOM UI automation

_Importance: 2 · Confidence: 1_
