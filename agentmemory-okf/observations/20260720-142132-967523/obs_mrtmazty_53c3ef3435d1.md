---
type: FileRead
title: Viewer auth token handling in index.html
description: Reading lines 1217-1241 of /Volumes/AI/agentmemory/src/viewer/index.html
resource: agentmemory://observation/obs_mrtmazty_53c3ef3435d1
tags: ["sessionStorage token storage", "viewer authentication", "AGENTMEMORY_SECRET", "vanilla JavaScript in HTML", "fileread"]
timestamp: 2026-07-20T19:28:36.834787+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The viewer frontend stores an auth token in sessionStorage and displays a prompt asking the user to enter AGENTMEMORY_SECRET to unlock API access. This reveals the client-side authentication flow for the agent memory viewer.

## Facts
- File /Volumes/AI/agentmemory/src/viewer/index.html is 4210 lines total and 201485 bytes.
- getViewerToken() reads VIEWER_TOKEN_STORAGE_KEY from sessionStorage and returns '' on failure.
- setViewerToken(token) writes the token to sessionStorage or removes the key when token is empty, wrapped in try/catch.
- showViewerAuthPrompt() renders a panel into #viewer-auth with title "Viewer authorization required" and a password input labelled AGENTMEMORY_SECRET plus an Unlock button with data-action="save-viewer-token".

## Concepts
- sessionStorage token storage
- viewer authentication
- AGENTMEMORY_SECRET
- vanilla JavaScript in HTML

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 4 · Confidence: 1_
