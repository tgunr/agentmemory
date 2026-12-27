---
type: Error
title: computer_use screen capture failed
description: cua-driver get_desktop_state returned no JSON on user's display
resource: agentmemory://observation/obs_my23g49z_3a6f5af789ca
tags: ["computer_use", "screen capture", "screencapture", "cua-driver", "デスクトップスクリーンショット", "error"]
timestamp: 2026-12-24T21:48:52.775567+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A computer_use tool call to capture the user's screen failed because the underlying screencapture command could not create an image from the main display (exit status 1). The cua-driver returned no JSON, causing the vision-based desktop state capture to error out after 356ms.

## Facts
- tool_name: computer_use, action: capture, mode: vision, app: screen, device: user
- duration_ms: 356, is_error: true, status: error
- error: Desktop screenshot failed: screencapture failed for main display with status exit status: 1: could not create image from display
- task_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
- tool_call_id: call_2b8936dc34c458c92fb740ba
- turn_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192:local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192:3db9df8c

## Concepts
- computer_use
- screen capture
- screencapture
- cua-driver
- デスクトップスクリーンショット

_Importance: 4 · Confidence: 1_
