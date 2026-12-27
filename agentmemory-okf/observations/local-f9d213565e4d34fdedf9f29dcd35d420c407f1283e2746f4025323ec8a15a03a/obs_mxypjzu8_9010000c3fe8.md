---
type: Error
title: desktop_preview read failed — no preview tab loaded
description: post_tool_call hook returned error status after 117ms
resource: agentmemory://observation/obs_mxypjzu8_9010000c3fe8
tags: ["desktop preview bridge", "open_preview", "preview tab", "error"]
timestamp: 2026-12-22T12:56:40.496032+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

The desktop_preview tool attempted a read action but errored because no preview page was loaded. The bridge requires open_preview to be called first, or the desktop app may be outdated relative to the backend. Preview functionality remains unavailable until the prerequisite is satisfied.

## Facts
- Tool: desktop_preview, action: read, count: 500
- Error: No preview tab answered; no page is loaded or bridge timed out
- Suggested fix: call open_preview first, or update the desktop app if older than backend
- is_error: true, status: error, duration_ms: 117
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- tool_call_id: call_b8d86b24558d63259c0423ea

## Concepts
- desktop preview bridge
- open_preview
- preview tab

_Importance: 3 · Confidence: 1_
