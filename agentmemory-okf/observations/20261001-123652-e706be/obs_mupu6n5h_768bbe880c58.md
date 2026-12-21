---
type: FileRead
title: Read loadDirectory function in main.js
description: Lines 880-914 of imgtagplus/static/main.js
resource: agentmemory://observation/obs_mupu6n5h_768bbe880c58
tags: ["JavaScript fetch API", "directory browsing", "sandbox mode", "fileread"]
timestamp: 2026-10-01T17:57:13.009033+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Read a portion of the frontend JavaScript file main.js containing the loadDirectory function, which fetches directory contents from a /api/browse endpoint and renders them as clickable buttons. The function manages current path state, sandbox warnings, empty folder messages, and error handling for directory browsing in the imgtagplus application.

## Facts
- Read offset 880, limit 35 from /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js
- File has 1202 total lines, 49484 bytes, truncated output showing lines 880-914
- loadDirectory async function calls /api/browse?path= to enumerate directories server-side
- Browser cannot enumerate local folders directly; dialog proxies through the API
- Handles sandbox mode by showing/hiding sandboxWarning element based on data.sandbox
- Renders directory items as buttons with hover/focus styling classes
- Displays error messages via escapeHtml(data.detail) on failed responses

## Concepts
- JavaScript fetch API
- directory browsing
- sandbox mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_
