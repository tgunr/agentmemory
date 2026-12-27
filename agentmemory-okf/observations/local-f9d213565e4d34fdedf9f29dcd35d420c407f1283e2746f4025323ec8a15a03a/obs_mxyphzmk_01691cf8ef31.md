---
type: Error
title: drive_preview failed: Hermes Desktop app outdated
description: post_tool_call hook observation
resource: agentmemory://observation/obs_mxyphzmk_01691cf8ef31
tags: ["drive_preview", "Hermes Desktop app", "preview bridge version mismatch", "error"]
timestamp: 2026-12-22T12:55:06.908908+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The drive_preview tool returned an error because the Hermes Desktop app renderer is outdated and not listening for preview action requests. The backend tool is newer than the desktop app build, so the bridge has nothing to respond. The user should update the desktop app and reopen a preview before retrying.

## Facts
- Tool: drive_preview with action=elements, full=true, max=600
- Status: error, is_error: true, duration_ms: 85
- Error: No Hermes Desktop window answered the preview action request
- Cause: desktop app renderer bridge is older than the tool backend; app build needs updating
- Suggested fix: Update Hermes Desktop app, open a page with open_preview, retry after cooldown
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- tool_call_id: call_dfd7b3bd7518038fb483f5e5

## Concepts
- drive_preview
- Hermes Desktop app
- preview bridge version mismatch

_Importance: 5 · Confidence: 1_
